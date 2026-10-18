Model | Responsibilities | Collaborators
-- | -- | --
UserProfile | Holds identity, contact info, roles, and notification preference. Knows whether it has a given role. | Role, AppNotification (preference gates delivery)
Campsite | Holds listing details, location, and rating aggregate. Knows its owner. | UserProfile (owner), Lottery, Reservation, Rating
Lottery | Holds the registration and booking windows, winner count, capacity, and status. Knows whether it is open for joining right now. | Campsite (1..n), LotteryEntry, LotteryStatus
LotteryEntry | Holds one entrant's participation and status. | Lottery, UserProfile, EntryStatus
Reservation | Holds the booked dates, guest count, status, and rules acknowledgement. | Campsite, Lottery, UserProfile (entrant and owner), ReservationStatus
AppNotification | Holds a message, type, recipient | UserProfile (sender and recipient), Lottery, NotificationType
OwnerMessage | Holds a message from an owner to a reserving entrant. | Reservation, UserProfile
Rating | Holds one entrant's score for a campsite. | Campsite, UserProfile
AuditLogEntry | Records an admin action with its reason. | UserProfile (admin), any target ID

| Repository | Responsibilities | Collaborators |
|---|---|---|
| AuthRepository | Anonymous sign-in, current UID, check user role, sign-out. | Firebase Auth |
| UserRepository | Get, update, delete profile; store roles and FCM token. | UserProfile |
| CampsiteRepository | Create, update, getById, getByOwner, name-prefix search, published-only queries. | Campsite |
| LotteryRepository | Create, update, getById, getActiveForCampsite, getByOwner. | Lottery |
| EntryRepository | Transactional join/leave (duplicate and capacity checks, count update); list by lottery/entrant; batch status update for the draw. | LotteryEntry, Lottery |
| ReservationRepository | Atomic create (reservation + entry → BOOKED), cancel, reject; query by entrant/owner/status/date. | Reservation, LotteryEntry |
| NotificationRepository | Persist history; query by recipient, sender, or all (admin); mark read. | AppNotification |
| MessageRepository | Persist and query owner messages; admin audit queries. | OwnerMessage |
| RatingRepository | Save rating and update campsite average/count in one transaction. | Rating, Campsite |
| ImageRepository | Upload/delete in Storage and keep the Firestore URL in sync. | Campsite, UserProfile, Firebase Storage |
| AdminRepository | Privileged removals (campsite, profile, image, owner) and audit-log writes. | Campsite, UserProfile, ImageRepository, AuditLogEntry |

Controller | Responsibilities | Collaborators
-- | -- | --
AuthController | Anonymous sign-in, current UID, role session (active role) | AuthRepository, UserRepository
ProfileController | Edit, validate, and delete profile; picture; notification preference | UserRepository, ImageRepository, Validators
SearchController | Search and filter campsites, produce result list | CampsiteRepository, CampsiteFilter
CampsiteDetailsController | Load campsite and active lotteries | CampsiteRepository, LotteryRepository
WaitlistController | Join and leave (transactional), owner's waitlist view | EntryRepository, LotteryRepository, Validators
LotteryResultController | Show win/lose, decline, choose campsite and dates | EntryRepository, AvailabilityCalculator
ReservationController | Book, cancel, reject, list by status, CSV export | ReservationRepository, AvailabilityCalculator, NotificationController
CampsiteManagementController | Create, update, list owned campsites, image upload | CampsiteRepository, ImageRepository, Validators
LotteryManagementController | Create and update lotteries, set periods, winner count, capacity | LotteryRepository, Validators
DrawController | Run the draw, update statuses, trigger notifications | LotteryDrawer, EntryRepository, NotificationController
NotificationController | Write in-app record, send push if not opted out, owner broadcasts | NotificationRepository, UserRepository
QrController | Generate and parse QR codes, resolve to campsite | QrCodeGenerator, CampsiteRepository
AdminController | Browse and remove campsites, profiles, images, owners; write audit log; view logs | AdminRepository, ImageRepository, NotificationRepository
MessagingController | Owner messages a reserving entrant; entrant reads messages. | MessageRepository, ReservationRepository, NotificationController
RatingController | Check eligibility, submit/update rating. | RatingRepository, ReservationRepository, Validators
PolicyController` | Provide static app policy text. | none (static resource)

| Enum | Responsibilities | Collaborators |
|---|---|---|
| Role | Store user roles: ENTRANT, OWNER, ADMIN | UserProfile, AuthController |
| LotteryStatus | Store lottery process stages: DRAFT, OPEN, CLOSED, DRAWN | Lottery |
| EntryStatus | Store user entry status: WAITING, WITHDRAWN, SELECTED, NOT_SELECTED, DECLINED, BOOKED | LotteryEntry |
| ReservationStatus | Store reservation status: CONFIRMED, CANCELLED_BY_ENTRANT, REJECTED_BY_OWNER, COMPLETED | Reservation |
| NotificationType | Store notification type: WINNER, NOT_SELECTED, RESERVATION_CONFIRMED, CANCELLATION, OWNER_BROADCAST, OWNER_MESSAGE | AppNotification |

| Helper | Responsibilities | Collaborators |
|---|---|---|
| Validators | Static, stateless field checks: email, phone, name, date range, positive int, rating range. Returns a ValidationResult. | ValidationResult, UserProfile, CampsiteManagement, LotteryManagement, Search, WaitlistControllers |
| ValidationResult | Holds valid flag and error message for display. | Validators |
| AvailabilityCalculator | Computes reservable dates: booking period minus confirmed reservations, per campsite. | Lottery, Campsite, Reservation |
| LotteryDrawer | Randomly selects N unique WAITING entries; assigns SELECTED / NOT_SELECTED. | Lottery, LotteryEntry |
| CampsiteFilter | Applies location, date, and guest-count filters to fetched campsites. | Campsite, AvailabilityCalculator |
| QrCodeGenerator | Encodes a campsite deep link as a QR bitmap/payload. | Campsite, ZXing (QR code generator/decoder) |
| QrCodeParser | Decodes and validates a scanned payload; rejects unsupported/invalid links. | QrController |
| CsvFormatter | Builds CSV text for a reservation or cancellation. | Reservation |

| View | Responsibilities | Collaborators |
|---|---|---|
| EntrantDashboardView | Receives searches, location, dates, and filters. Displays matching campsites. | SearchController, CampsiteDetailsController |
| CampsiteDetailsView | Displays amenities, occupancy, rating, price, map pins. Displays lottery status and handles joining waitlists. | CampsiteDetailsController, WaitlistController |
| BookingView | Displays date selector for lottery winners, and campsite rules and policies. Handles declining opportunities. | LotteryResultController, ReservationController |
| TripsView | Displays active and past tabs. Shows booking details, reservation IDs, and cancellation policies. Handles cancel confirmation. | ReservationController |
| OwnerDashboardView | Displays published campsites, and required actions. Shortcut to managing lotteries and bookings. | CampsiteManagementController, LotteryManagementController |
| CampsiteEditorView | Receives registration details, and handles QR code generation for the listing. | CampsiteManagementController, QrController |
| LotteryEditorView | Configures lottery registration and booking periods. Collects the number of winners and waitlist capacity limits. | LotteryManagementController |
| WaitlistView | Displays all entrants and their current statuses. Handles automatic draw after registration deadline. Opens composer to handle notifications. | WaitlistController, DrawController, NotificationController |
| OwnerReservationView | Displays calendar with booked, blocked, and available dates. Displays entrant stay details, and handles rejecting reservations or sending messages | ReservationController, MessagingController |
| AdminDashboardView | Displays moderation overview, flagged campsites, images, and profiles. Handles switching active role between Administrator, Owner, and Entrant. | AdminController, AuthController |
| ModerationView | Displays user profiles, campsite listings, and images which are able to be searched and filtered. Displays report summaries. Handles removal dialogue including reasons. | AdminController |
| NotificationView | Displays unread and archived notifications, while distinguishing between WINNER, NOT SELECTED, and system alerts. | NotificationController |
| ConfirmationView | Displays confirmation dialogue for various high-impact decisions before proceeding. | Various Controllers |