# CONVOY Security Specification (Phase 0 TDD)

## 1. Data Invariants

1. **Zero Public Access**: No unauthenticated or unverified (`email_verified == false`) account may read or write any CONVOY collection.
2. **Approval Gate**: Pending, rejected, or suspended users cannot read fleet operational data (`buses`, `routes`, `stops`, `trips`, `liveLocations`, `announcements`) or submit updates. Only `approvalStatus == 'approved'` users have portal access.
3. **No Self-Assigned Privilege Escalation**: A non-bootstrap user registering in `users/{uid}` is strictly constrained to `role == 'student'` and `approvalStatus == 'pending'`. Owners cannot mutate `role`, `approvalStatus`, `assignedBusId`, `assignedRouteId`, `uid`, `email`, or `createdAt`.
4. **Transport Admin Boundary**: `transport_admin` can approve/reject users and assign `student` or `driver` roles, but cannot promote anyone to `super_admin` or `transport_admin`, nor modify a `super_admin` user document.
5. **PII Isolation**: `users/{uid}` and `drivers/{driverId}` contain PII (`email`, `phone`, `licenseNumber`) and cannot be read by students or unrelated drivers.
6. **Driver Trip Isolation**: A driver can only start, update, or end trips where `existing().driverUid == request.auth.uid`, and cannot alter `busId`, `routeId`, `driverUid`, `scheduledDeparture`, or `createdAt`. Completed or cancelled trips are terminally locked for drivers.
7. **Live GPS Ownership & Active Trip Check**: A driver can only write `liveLocations/{busId}` when `incoming().driverUid == request.auth.uid`, `incoming().busId == busId`, `incoming().recordedAt == request.time`, and the referenced `trips/{tripId}` exists, belongs to that driver and bus, and has status `'active'` or `'emergency'`.
8. **Student Read-Only Enforcement**: Students can never create, update, or delete `buses`, `drivers`, `routes`, `stops`, `trips`, `liveLocations`, or `announcements`.
9. **Immutable Audit Trail**: `auditLogs` are append-only (`update` and `delete` are permanently denied for all roles including `super_admin`), readable only by admins.
10. **Strict Payload Schema & Temporal Integrity**: Every write validates required + allowed keys (`hasAll` + `hasOnly`), string `.size()` bounds, coordinate ranges, and server `request.time` on `createdAt`/`updatedAt`/`recordedAt`.

## 2. The "Dirty Dozen" Adversarial Payloads (Expected: PERMISSION_DENIED)

1. **Self-Promotion on Sign-Up**: Non-bootstrap user creates `users/{uid}` with `role: 'super_admin'` and `approvalStatus: 'approved'`.
2. **Owner Approval Bypass**: Pending student updates `users/{uid}` changing `approvalStatus: 'approved'` or `role: 'transport_admin'`.
3. **Unverified Email Spoof**: User with `email: 'azmainvai420@gmail.com'` and `email_verified: false` attempts write or admin read.
4. **Shadow Ghost Field Injection**: Admin or driver includes unexpected key `isVerified: true` on `buses/{busId}` or `liveLocations/{busId}`.
5. **Cross-User PII Scraping**: Approved student executes `get` or `list` on `users` or `drivers`.
6. **Unapproved User Data Read**: User with `approvalStatus: 'pending'` reads `liveLocations/{busId}` or `routes/{routeId}`.
7. **Driver Hijacking Another Driver's Trip**: Driver A attempts to update `trips/{tripId}` owned by Driver B (`status: 'active'`).
8. **GPS Spoofing on Completed Trip**: Assigned driver writes `liveLocations/{busId}` referencing a `completed` or non-existent `tripId`.
9. **GPS Spoofing for Another Bus**: Driver A writes `liveLocations/{otherBusId}` with `driverUid: DriverA`.
10. **Student Write Attempt**: Approved student attempts to create an `announcement` or update a `trip`.
11. **Terminal Trip Re-Open**: Driver attempts to revert a `completed` trip back to `active`.
12. **Audit Log Tampering**: Even a `super_admin` attempts to `update` or `delete` an existing `auditLogs/{logId}` document.
