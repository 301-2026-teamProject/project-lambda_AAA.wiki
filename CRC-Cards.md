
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

