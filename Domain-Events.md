<html><head></head><body><h1>Domain Events</h1>
<h2>What is it?</h2>
<p>A record of <strong>something that happened</strong> in the domain. Named in past tense.</p>
<p><strong>Analogy:</strong> A receipt or a doorbell ring. It says "this happened." It doesn't tell anyone what to do.</p>
<h2>Our events</h2>
<pre><code class="language-python">@dataclass(frozen=True)
class ManuscriptSaved:
    manuscript_id: UUID
    project_id: UUID
    section_id: UUID
    body: str

@dataclass(frozen=True)
class SourceAdded:
    source_id: SourceId
    project_id: UUID
    file_ref: str

@dataclass(frozen=True)
class SourceRemoved:
    source_id: SourceId
    project_id: UUID
</code></pre>
<ul>
<li><code>frozen=True</code>: facts about the past can't be edited.</li>
<li>Carry just enough data for listeners.</li>
</ul>
<h2>Who creates events? The aggregate.</h2>
<pre><code class="language-python">def edit_section_body(self, section_id, body):
    for section in self.sections:
        if section.id == section_id:
            section.edit_body(body)
            self._events.append(ManuscriptSaved(...))   # record it
</code></pre>
<p>The aggregate <strong>collects</strong> events in <code>_events</code>. It does not send them.</p>
<h2>Pulling events</h2>
<pre><code class="language-python">def pull_events(self) -&gt; list:
    events, self._events = self._events, []   # hand over and clear
    return events
</code></pre>
<p><strong>Analogy:</strong> Emptying a mailbox. Take the letters, box is now empty, so nothing is sent twice.</p>
<h2>Who publishes? The service.</h2>
<pre><code class="language-python">manuscript.edit_section_body(section_id, body)
self._repository.save(manuscript)                    # 1. save first
self._publisher.publish(manuscript.pull_events())    # 2. then announce
</code></pre>
<p>Order matters: save, then announce.</p>
<h2>Naming guide</h2>

Good (past tense) | Bad (command)
-- | --
SourceAdded | AddSource
ManuscriptSaved | SaveManuscript


<h2>Life cycle</h2>
<pre><code>Aggregate method → _events list → service pulls → EventPublisher → handlers
</code></pre></body></html>

<html><head></head><body><h1>Event Handling</h1>
<h2>What is it?</h2>
<p>A <strong>handler</strong> is code that reacts to an event. The <strong>event bus</strong> delivers events to handlers.</p>
<p><strong>Analogy:</strong> A radio station (bus) broadcasts. Listeners (handlers) tune in to the channels they care about.</p>
<h2>The bus</h2>
<pre><code class="language-python">class InProcessEventBus(EventPublisher):
    def subscribe(self, event_type, handler):
        self._handlers[event_type].append(handler)

    def publish(self, events):
        for event in events:
            for handler in self._handlers.get(type(event), []):
                try:
                    handler(event)
                except Exception:
                    logger.exception(...)
</code></pre>
<ul>
<li><code>subscribe</code>: "call me when <code>X</code> happens."</li>
<li><code>publish</code>: find handlers by event type and call each.</li>
<li>One failing handler is logged and <strong>does not crash</strong> the others or the request.</li>
</ul>
<h2>Subscribing (wiring)</h2>
<pre><code class="language-python"># assistant/module.py
event_bus.subscribe(SourceAdded, on_source_added)
event_bus.subscribe(SourceRemoved, on_source_removed)
event_bus.subscribe(ManuscriptSaved, on_manuscript_saved)
</code></pre>
<h2>A handler is a callable class</h2>
<pre><code class="language-python">class OnManuscriptSaved:
    def __call__(self, event: ManuscriptSaved) -&gt; None:
        indexed = self._repository.get_by_doc_ref_id(DocumentRefId(event.manuscript_id))
        if indexed is None:
            # first save → create a new IndexedDocument
        else:
            indexed.mark_stale()          # content changed → needs reindex
            self._repository.save(indexed)
        self._queue.enqueue_index(doc_ref_id)
</code></pre>
<h2>Handler behavior table</h2>

Event | Handler | If new | If existing
-- | -- | -- | --
SourceAdded | OnSourceAdded | create, enqueue | mark stale if searchable, enqueue
SourceRemoved | OnSourceRemoved | do nothing | mark stale (skip if INDEXING)
ManuscriptSaved | OnManuscriptSaved | create, enqueue | mark stale, enqueue


<h2>Good handler habits</h2>
<ul>
<li><strong>Idempotent:</strong> running twice shouldn't break anything (note the "already exists?" checks).</li>
<li><strong>Small:</strong> translate the event into an action, nothing more.</li>
<li><strong>Defensive:</strong> <code>OnSourceRemoved</code> skips documents currently <code>INDEXING</code> instead of crashing the state machine.</li>
</ul>
<h2>Limitations (good to know)</h2>
<ul>
<li><strong>Synchronous:</strong> the publisher waits for handlers to finish.</li>
<li><strong>In memory:</strong> events are lost if the process dies.</li>
<li><strong>Swallowed errors:</strong> failures are only logged, not retried.
A real message broker (RabbitMQ, Kafka) would solve these later.</li>
</ul></body></html>