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