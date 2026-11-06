<html><head></head><body><h1>Bounded Contexts</h1>
<h2>What is it?</h2>
<p>A <strong>context</strong> is a self-contained part of the app with its own models, rules, and vocabulary.</p>
<p><strong>Analogy:</strong> A university has separate offices: Registrar, Library, Cashier. Each keeps its own records and rules. The word "student" means something slightly different in each office.</p>
<h2>Contexts in our project</h2>

Context | Folder | Job
-- | -- | --
Identity | domain/identity | Users, login, registration
Project | domain/project | Thesis projects, members, ownership
Manuscript | domain/manuscript | Thesis documents and sections
Source Library (src_lib) | domain/src_lib | Reference sources (papers, PDFs)
Assistant | domain/assistant | Indexing text so an AI can search it
Revision History | domain/revision_history | Versions/branches of a manuscript


<h2>Same word, different meaning</h2>
<p><code>ProjectId</code> exists in <strong>three</strong> contexts (project, manuscript, assistant). Each is its own class.</p>
<pre><code class="language-python"># manuscript/models/value_objects.py
class ProjectId: ...   # "which project owns this manuscript"

# assistant/models/value_objects.py
class ProjectId: ...   # "which project does this indexed doc belong to"
</code></pre>
<p>They look alike but are <strong>not shared</strong>. That keeps contexts independent.</p>
<h2>Folder layout inside a context</h2>
<pre><code>domain/manuscript/
  models/          # aggregates, entities, value objects, events, errors
  services/        # use cases (CreateManuscriptService...)
  infrastructure/  # ports (interfaces) + adapters (implementations)
  api/             # Flask routes, request schemas
</code></pre>
<h2>Wiring</h2>
<p><code>bootstrap/contexts/&lt;name&gt;/module.py</code> builds each context's services. <code>container.py</code> collects them all.</p>
<h2>Why bother?</h2>
<ul>
<li>Change one context without breaking others.</li>
<li>Smaller, easier-to-understand code.</li>
<li>Teams can work on different contexts in parallel.</li>
</ul></body></html>

<html><head></head><body><h1>Cross-Context Communication</h1>
<h2>The problem</h2>
<p>Contexts must stay separate, but sometimes one needs to react to another.
Example: when a user adds a <strong>source</strong>, the <strong>assistant</strong> must index it.</p>
<h2>Bad way: direct calls</h2>
<pre><code class="language-python"># Source Library calling Assistant directly  ❌
class AddSourceService:
    def execute(...):
        ...
        assistant_service.index(source)   # now src_lib depends on assistant
</code></pre>
<p>Now the contexts are glued together.</p>
<h2>Good way: announce, don't call</h2>
<p>Source Library shouts "a source was added!" and moves on. Whoever cares, listens.</p>
<p><strong>Analogy:</strong> A school bulletin board. The Registrar posts "Enrollment closed." The Cashier and the Library read it and act. The Registrar never phones them.</p>
<h2>How it works in our code</h2>
<pre><code>AddSourceService
   │  1. saves Source
   │  2. publisher.publish(source.pull_events())
   ▼
InProcessEventBus   ← the bulletin board
   │
   ▼
OnSourceAdded (assistant context)
   │  creates IndexedDocument, enqueues index job
   ▼
IndexJobQueue → IngestionWorker
</code></pre>
<h2>Who talks to whom</h2>

Event (from) | Handler (in Assistant) | Reaction
-- | -- | --
SourceAdded (src_lib) | OnSourceAdded | create IndexedDocument + enqueue
SourceRemoved (src_lib) | OnSourceRemoved | mark document stale
ManuscriptSaved (manuscript) | OnManuscriptSaved | create/mark stale + enqueue


<h2>Rules of thumb</h2>
<ul>
<li>The publisher <strong>doesn't know</strong> who listens.</li>
<li>The listening context imports the event class, never the other context's services.</li>
<li><code>container.py</code> creates the bus first so handlers subscribe <strong>before</strong> anything publishes.</li>
<li>Cross-context ids travel as plain <code>UUID</code> (see <code>SourceAdded.project_id</code>), then each side wraps them in its own value object.</li>
</ul>
<h2>Trade-off</h2>
<p>Less coupling, but flow is harder to trace. Look for <code>subscribe(...)</code> in <code>assistant/module.py</code> to see the map.</p></body></html>