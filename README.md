# Booking conflict service

A minimal Python 3.10+ standard-library implementation of conflict-safe provider booking and cancellation. It uses an in-memory store; it has no frontend or external dependencies.

## Run

From this directory:

```powershell
python -m unittest discover -s tests -v
```

Use it from Python by placing this directory on `PYTHONPATH` (or running Python from this directory):

```python
from booking_service import BookingService, BookingConflict

service = BookingService()
appointment = service.book(
    "booking-1", "provider-1",
    "2030-01-01T10:00:00Z", "2030-01-01T11:00:00Z",
)
service.cancel(appointment.booking_id)  # "cancelled"
```

`book()` returns an immutable `Appointment`. It raises `InvalidBooking` for invalid input or a reused booking ID, and `BookingConflict` for an overlapping active appointment. `cancel()` returns `cancelled`, `not_found`, or `already_cancelled`.

## Design specification

- **Input:** Non-empty booking and provider IDs plus ISO 8601 start and end timestamp strings.
- **Time rules:** Timestamps must include a zero UTC offset (`Z` or `+00:00`). Naive timestamps and nonzero offsets are rejected. End must be later than start.
- **Conflict rule:** A booking conflicts only with an active appointment for the same provider when `new_start < existing_end and existing_start < new_end`.
- **Interval semantics:** Intervals are half-open `[start, end)`, which permits exact adjacency.
- **Cancellation:** Cancellation retains the record, marks it cancelled, and excludes it from future conflict checks. Repeated or missing cancellations have distinct results.
- **Atomicity:** One reentrant lock protects ID uniqueness, overlap checks, insertions, cancellation, and snapshots. A competing pair of overlapping calls can commit at most one booking in a single service instance.
- **Persistence:** Process-local memory only; service restart loses bookings.

## Assumptions and invariant

IDs are opaque, case-sensitive strings trimmed at their edges. Booking IDs are unique for the lifetime of the service, including cancelled records. Times are provided by the caller and are not checked against a clock or business hours. The invariant is: for every provider, no two non-cancelled stored intervals overlap.

## Limitations

The lock only coordinates threads using the same `BookingService` object in one process. It does not coordinate separate processes or service instances and is not durable. Production multi-process deployments need a shared transactional store with an appropriate uniqueness/locking strategy. There is no rescheduling, deletion, authentication, persistence, or API server.

## AI use and verification record

AI prompt used (this task request): “Implement the supplied scheduling service coding assessment end to end. No starter project is visible, so check attached files and if none use a minimal Python standard-library in-memory service with UTC validation, half-open intervals, lock-protected atomic booking/cancellation, and focused tests including concurrency. Provide runnable code and test commands, design specification, assumptions/invariant, limitations, and honest AI prompt/use record distinguishing AI verification from candidate independent review. Package all deliverables together, execute tests and report actual evidence. Do not add frontend or infrastructure.”

AI response summary: proposed a small standard-library service with explicit UTC parsing, half-open overlap predicate, lock-protected check-and-insert/cancel, a concurrency race test, and written design/assumption/limitation notes. These suggestions were accepted and implemented in this package.

Verification record: AI assistance produced the implementation and test plan, then executed the documented `unittest` command; all 8 tests passed (see `TEST_RESULTS.txt`). AI also checked the source and test cases against the listed criteria. No independent candidate review has been performed or claimed in this record; the candidate should review the code and evidence before submission.
