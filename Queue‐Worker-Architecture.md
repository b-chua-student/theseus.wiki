<html><head></head><body><h1>Queue-Worker Architecture</h1>
<h2>The idea</h2>
<p>Don't do slow work right away. Put a <strong>job</strong> on a queue. A <strong>worker</strong> picks it up and does it.</p>
<p><strong>Analogy:</strong> A restaurant. The waiter writes an order ticket and clips it to the rail (queue). The cook (worker) takes tickets and prepares food. The waiter doesn't cook, so he can keep serving.</p>
<h2>Why?</h2>
<p>Indexing is slow: read file, parse, chunk, embed, store. Users shouldn't wait for it.</p>
<h2>Pieces in our code</h2>

Piece | Role | File
-- | -- | --
IndexJobQueue | Port: enqueue_index(doc_ref_id) | ports/index_job_queue.py
InProcessIndexJobQueue | Adapter: runs worker or stores job | adapters/in_process_index_job_queue.py
IngestionWorker | Does the actual indexing | services/ingestion_worker.py
Handlers | Producers: enqueue jobs | services/handlers/


<p>Because the queue is a <strong>port</strong>, swapping in Celery means writing one new adapter.</p>
<h2>Key takeaway</h2>
<p>Producers say <em>what</em> needs doing. Workers decide <em>how</em>. The queue sits between so neither waits on the other.</p></body></html>