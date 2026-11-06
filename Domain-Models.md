<html><head></head><body><h1>Aggregates, Entities, Value Objects</h1>
<h2>Value Object (VO)</h2>
<p>Defined by its <strong>value</strong>. No identity. Immutable. Validates itself.</p>
<p><strong>Analogy:</strong> A ₱100 bill. Any ₱100 bill is as good as another.</p>
<pre><code class="language-python">@dataclass(frozen=True)
class Heading:
    value: str
    def __post_init__(self):
        if not self.value.strip():
            raise InvalidHeadingError("Heading must not be blank.")
</code></pre>
<ul>
<li><code>frozen=True</code> → can't change after creation.</li>
<li>Invalid values can't exist. If you hold a <code>Heading</code>, it's valid.</li>
<li>Examples: <code>Email</code>, <code>ProjectName</code>, <code>ManuscriptTitle</code>, <code>SourceId</code>.</li>
</ul>
<h2>Entity</h2>
<p>Defined by its <strong>identity (id)</strong>. Its data can change.</p>
<p><strong>Analogy:</strong> A student. Changes address or name, still the same student (same ID number).</p>
<pre><code class="language-python">@dataclass(eq=False)
class Section:
    id: SectionId
    heading: Heading
    body: str = ""
    def edit_body(self, body: str) -&gt; None:
        self.body = body
</code></pre>
<p>Other entities: <code>Member</code> (in Project).</p>
<h2>Aggregate</h2>
<p>A <strong>cluster</strong> of entities and VOs treated as one unit, with one <strong>root</strong> that guards the rules.</p>
<p><strong>Analogy:</strong> A book. Pages (sections) belong to the book. You don't tear a page out through the back door; you ask the book.</p>
<pre><code class="language-python">class Manuscript:                    # aggregate root
    sections: list[Section]          # entities inside

    def append_section(self, parent_id, heading): ...
    def edit_section_body(self, section_id, body): ...
</code></pre>
<p>Outside code calls <code>manuscript.edit_section_body(...)</code>, never <code>section.body = ...</code> directly.</p>
<h2>Our aggregates</h2>

Aggregate root | Context | Contains
-- | -- | --
User | identity | VOs: Email, DisplayName, PasswordHash
Project | project | Member entities, VOs
Manuscript | manuscript | Section entities
Source | src_lib | VOs: SourceTitle, Author
IndexedDocument | assistant | Chunks, IndexStatus
RevisionHistory | revision_history | Revisions, Branches


<h2>Rule of thumb</h2>
<p>One service call → load <strong>one</strong> aggregate → change it → save it.</p></body></html>