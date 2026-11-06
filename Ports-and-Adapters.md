<html><head></head><body><h1>Infrastructure: Ports and Adapters</h1>
<h2>The idea</h2>
<p>The domain defines <strong>what it needs</strong> (port). Infrastructure provides <strong>how</strong> (adapter).</p>
<p><strong>Analogy:</strong> A wall socket (port) and a plug (adapter). The socket shape is fixed. Any plug that fits works: phone charger, lamp, laptop. The wall doesn't care.</p>
<h2>Port = abstract class</h2>
<pre><code class="language-python"># domain/manuscript/infrastructure/ports/manuscript_repository.py
class ManuscriptRepository(ABC):
    @abstractmethod
    def save(self, manuscript: Manuscript) -&gt; None: ...
    @abstractmethod
    def get_by_id(self, manuscript_id: ManuscriptId) -&gt; Manuscript | None: ...
</code></pre>
<p>It says <em>what</em>, not <em>how</em>.</p>
<h2>Adapter = concrete implementation</h2>
<pre><code class="language-python"># adapters/in_memory_manuscript_repository.py
class InMemoryManuscriptRepository(ManuscriptRepository):
    def save(self, manuscript):
        ...  # stores in a Python list
</code></pre>
<p>Later you could write <code>PostgresManuscriptRepository</code> with the same methods. <strong>No service code changes.</strong></p>
<h2>Services depend on the port only</h2>
<pre><code class="language-python">class GetManuscriptService:
    def __init__(self, repository: ManuscriptRepository): ...
</code></pre>
<p>Not on <code>InMemory...</code>. This is <strong>dependency injection</strong>: the container hands in the real adapter.</p>
<h2>Ports and adapters in our project</h2>

Port | Adapter (today)
-- | --
ManuscriptRepository | InMemoryManuscriptRepository
ProjectRepository | InMemoryProjectRepository
IdentityRepository | InMemoryIdentityRepository
SourceRepository | InMemorySourceRepository
IndexedDocumentRepository | InMemoryIndexedDocumentRepository
PasswordHasher | ArgonPasswordHasher
EventPublisher | InProcessEventBus
IndexJobQueue | InProcessIndexJobQueue
DocumentParser, DocumentChunker, EmbeddingGenerator, VectorStore, SourceContentProvider | none yet (to be built)


<h2>Why it's useful</h2>
<ul>
<li><strong>Testing:</strong> swap in fakes, no database needed.</li>
<li><strong>Flexibility:</strong> change database/vendor without touching business logic.</li>
<li><strong>Focus:</strong> domain code stays pure Python.</li>
</ul>
<h2>Direction of dependency</h2>
<pre><code>API → Services → Domain models ← Ports ← Adapters
</code></pre>
<p>Adapters depend on the domain. The domain never depends on adapters.</p></body></html>