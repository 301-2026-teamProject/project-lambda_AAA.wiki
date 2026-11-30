## Controllers

Controller | Responsibilities | Collaborators
-- | -- | --
AdminNotificationController | Loads every notification in the database for the admin log screen. Exposes the logs, loading state, and error state. | NotificationDataSource, NotificationRepository, AppNotification, AdminNotificationView
AdminRatingController | Loads ratings for one campsite. Adds and removes ratings, then refreshes the list. Used by both the admin and entrant rating screens. | CampsiteRepository, Rating, AdminRatingView, EntrantRatingView
CampsiteDetailController | Loads a campsite, its ratings, and its lotteries. Identifies the entrant by device. Works out per-lottery join eligibility (not open, closed, full, joined, finished). Joins and leaves waitlists and discards stale async responses. | CampsiteDetailDataSource, FirestoreCampsiteDetailDataSource, CampsiteRepository, Campsite, Lottery, LotteryJoinPhase, LotteryJoinState, EntryStatus, CampsiteDetailView
CampsiteManagementController | Creates or edits a campsite after validating name, address, and occupancy. Checks ownership before updating. Geocodes addresses into a GeoPoint. Cascade-deletes a campsite from lotteries and entries. | CampsiteRepository, LotteryRepository, EntryRepository, Campsite, Lottery, LotteryEntry, Geocoder, CampsiteEditorView
CampsiteOwnerController | Loads and holds the campsites owned by one user for the owner home screen. | CampsiteRepository, Campsite, CampsiteOwnerView
DrawController | Draws lottery winners, either manually or automatically once registration has ended. Prevents repeat draws. Persists the new entry statuses and sends winner and non-winner notifications. | EntryRepository, LotteryRepository, NotificationController, NotificationRepository, LotteryDrawer, Lottery, LotteryEntry, EntryStatus, NotificationType
LotteryFormController (MultiSelectDropdown, CapacityCheck) | Provides reusable form widgets for lottery creation. MultiSelectDropdown is a generic checkbox dropdown. CapacityCheck shows whether winners fit within waitlist capacity. | Campsite, LotteryForm, LotteryScreen
MessagingController | Loads the people the current user can message (entrants for owners, owners for entrants). Validates and sends messages as notifications. | MessagingRepository, NotificationController, MessageContact, Role, NotificationType, MessagingView
NotificationController | Builds and saves notifications. Loads a user's notifications and marks them read. | NotificationDataSource, NotificationRepository, AppNotification, NotificationType
ProfileController | Exposes and updates profile fields and the notification toggle. Deletes a profile along with its owned campsites and lottery entries. | UserProfile, Firestore users collection, CampsiteRepository, CampsiteManagementController, EntryRepository, Role, EntrantProfileView
SearchController | Holds all campsites, profiles, and images. Filters campsites by text, location, guests, and dates, and profiles by text and ban status. Supplies the admin dashboard counts. | CampsiteRepository, UserRepository, Campsite, UserProfile, EntrantDashboardView, ModerationView, AdminDashboardView

## Models

Model | Responsibilities | Collaborators
-- | -- | --
AppNotification | Holds one notification or message: recipient, sender, lottery, type, read flag, and timestamp. Serializes to a Firestore map. | NotificationType, NotificationRepository, NotificationController
Campsite | Holds campsite data: owner, address, GeoPoint, occupancy, tags, rules, cancellation policy, price, rating, availability period, and image or QR data. | DateRange, Lottery, CampsiteTags, CampsiteFirestoreMapper, CampsiteRepository
CampsiteFirestoreMapper | Encodes and decodes Campsite to and from Firestore maps. Stores dates as strings and accepts the legacy LocalDate map format. | Campsite, Lottery, DateRange, CampsiteRepository, BookingRepository
CampsiteTags | Defines the fixed list of selectable campsite tags. | Campsite, TagSelector
DateRange | Holds a start and end date. Requires end after start. Checks overlap and lists its days. | Campsite, Lottery, Reservation, ReservationAvailability
EntrantStatus | Pairs an entrant's display name with their entry status for the waitlist view. | LotteryWaitlistView
EntryStatus | Enumerates entry states: WAITING, WITHDRAWN, SELECTED, NOT_SELECTED, DECLINED, BOOKED. | LotteryEntry, EntryRepository, BookingRepository, DrawController
Lottery | Holds lottery config: campsites, owners, registration and booking periods, winner count, and waitlist capacity. Tells whether registration is open or ended. Serializes to and from Firestore maps. | DateRange, LotteryRepository, LotteryForm, LotteryEntry, Campsite
LotteryDrawer | Randomly picks winners from WAITING entries and marks the rest as not selected. | LotteryEntry, EntryStatus, DrawController
LotteryEntry | Holds one entrant's link to a lottery and their status. Serializes to a Firestore map. | EntryStatus, EntryRepository, Lottery, UserProfile
LotteryForm | Holds lottery form input. Toggles campsites and collaborators. Validates dates, winners, and capacity before producing a Lottery. | Lottery, DateRange, LotteryScreen, CapacityCheck
MessageContact | Represents a messageable person in the context of a lottery and campsite. | MessagingRepository, MessagingController, MessagingView
NotificationType | Enumerates notification kinds: WINNER, NOT_SELECTED, RESERVATION_CONFIRMED, CANCELLATION, OWNER_BROADCAST, OWNER_MESSAGE, ENTRANT_MESSAGE. | AppNotification, NotificationView
QrCodeGenerator | Generates a QR bitmap for a campsite deep link. Saves it to Downloads and stores it as base64 on the campsite. | Campsite, Firestore, ZXing, CampsiteDetailView
Rating | Holds a reviewer name, star score, feedback, and creation time. | CampsiteRepository, RatingCard, EntrantRatingView
Reservation | Holds a booking: campsite, lottery, entrant, owner, stay period, guests, status, and rules-accepted time. Classifies itself as active or past and checks if it can be rejected. | DateRange, ReservationStatus, ReservationRepository, BookingRepository
ReservationAvailability | Computes the remaining reservable date ranges. It intersects the campsite and booking periods and removes past and booked nights. | DateRange, Reservation, BookingRepository, ReservationRepository
OwnerReservations | Groups reservations into active, past, cancelled, and rejected. | Reservation, ReservationRepository, OwnerCampsiteReservationsViewModel
ReservationStatus | Enumerates reservation states: ACTIVE, CANCELLED, REJECTED. | Reservation
Role | Enumerates ENTRANT, OWNER, and ADMIN. | UserProfile, MainActivity, MessagingController
UserProfile | Holds identity, contact info, roles, device ID, notification preference, and ban status. Provides update helpers. | Role, ProfileFirestoreMapper, UserRepository, ProfileController
ProfileFirestoreMapper | Encodes and decodes UserProfile to and from Firestore maps. | UserProfile, Role, UserRepository

## ViewModels and Data Sources

Class | Responsibilities | Collaborators
-- | -- | --
BookingViewModel | Drives the booking flow: loads the winning opportunity, selects a campsite, validates dates and guests, requires rules acceptance, then books or declines. Ignores stale responses. | BookingRepository, BookingOpportunity, BookingUiState, Reservation, DateRange, BookingScreen
CreateLotteryViewModel | Loads other owners and their campsites for multi-owner lotteries. | UserRepository, CampsiteRepository, UserProfile, Campsite, CreateLotteryScreen
EntrantLotteriesViewModel | Loads open lotteries and their campsite names for entrants. | LotteryRepository, CampsiteRepository, LotteryItem, EntrantLotteryView
LotteryViewModel | Creates and edits lotteries. | LotteryRepository, Lottery, CreateLotteryScreen, EditLotteryScreen
OwnerCampsiteReservationsViewModel | Loads a campsite's reservations by view (active, past, cancelled, booked calendar). Resolves entrant names. Rejects reservations and pages the calendar month. | ReservationRepository, UserRepository, Reservation, OwnerReservations, OwnerCampsiteReservationsView
OwnerCampsitesViewModel | Loads the owner's campsites sorted by name. | CampsiteRepository, Campsite, OwnerCampsiteView
OwnerLotteriesViewModel | Loads the owner's lotteries (including collaborator ones) with campsite names. | CampsiteRepository, LotteryRepository, LotteryItem, OwnerLotteryView
CampsiteDetailDataSource (interface) | Abstracts the data access the detail controller needs: campsite, lotteries, ratings, entrant ID, entry, join, and leave. | CampsiteDetailController, FirestoreCampsiteDetailDataSource
FirestoreCampsiteDetailDataSource | Firestore implementation of CampsiteDetailDataSource. Resolves the device identity via Firebase installation ID and delegates to the repositories. | CampsiteRepository, EntryRepository, UserRepository, Lottery, FirebaseInstallations
NotificationDataSource (interface) | Abstracts notification save, fetch, mark-read, and fetch-all. | NotificationController, AdminNotificationController, NotificationRepository

## Repositories

Repository | Responsibilities | Collaborators
-- | -- | --
BookingRepository | Loads a winner's opportunity. Computes available dates. Books atomically using a transaction and a per-campsite version document. Declines an opportunity. Lists won lotteries. | Firestore, Lottery, Campsite, Reservation, EntryStatus, ReservationAvailability, CampsiteFirestoreMapper, BookingViewModel
CampsiteRepository | CRUD for campsites, with a live snapshot listener. Queries by owner. Adds and removes ratings and updates the aggregate. Lists and removes campsite images. | Firestore, Campsite, CampsiteFirestoreMapper, Rating, SearchController, CampsiteDetailController
EntryRepository | Manages lottery entries: join (with capacity check), leave (WITHDRAWN), get, list by lottery or entrant, delete, and bulk status update. | Firestore, LotteryEntry, EntryStatus, DrawController, MessagingRepository
LotteryRepository | CRUD for lotteries, with a live snapshot listener. | Firestore, Lottery, LotteryViewModel, DrawController
MessagingRepository | Works out who may be messaged by following owner, campsite, lottery, and entry links. Excludes withdrawn, not-selected, and declined entries. | CampsiteRepository, LotteryRepository, EntryRepository, UserRepository, MessageContact
NotificationRepository | Saves, fetches, and marks notifications read. Fetches all for admins and lists those sent by an owner. Sends waitlist broadcasts transactionally and idempotently, honouring opt-out. | Firestore, AppNotification, NotificationType, EntryStatus, NotificationDataSource
ReservationRepository | Queries reservations by owner, entrant, or campsite. Gets booked and available dates. Updates status to rejected or cancelled. | Firestore, Reservation, OwnerReservations, ReservationAvailability
UserRepository | Resolves or creates a profile from the device installation ID. Provides profile CRUD, lookup of names by ID, and image listing and removal. | Firestore, UserProfile, ProfileFirestoreMapper, SearchController, MainActivity
UserProfilesRepository | Older profile cache with update and name lookup helpers. Largely superseded by UserRepository. | Firestore, UserProfile

## Major Views

View | Responsibilities | Collaborators
-- | -- | --
MainActivity / CampsiteReservationApp (root) | Hosts the Compose app. Identifies the user by device. Shows the ban screen if banned. Builds the role-based bottom tab bar and NavHost. Switches roles. Handles theme. | UserRepository, ProfileController, all top-level views, Role, ThemeController
CampsiteReservationApp (owner nav host) | Owner navigation: home, register, detail, edit, lottery edit, messages, sent notifications, and ratings. | CampsiteOwnerController, CampsiteManagementController, CampsiteDetailController, MessagingController
EntrantDashboardView | Entrant home. Provides search bar, filter dialog (location, dates, guests), campsite list, QR scan entry, and role switch. | SearchController, CampsiteCard, DateField, DarkModeToggle
CampsiteDetailView | Shows campsite details, ratings, and lotteries. Provides join and leave for entrants, and edit, QR, and waitlist actions for owners. Opens maps. | CampsiteDetailController, QrCodeGenerator, LotteryJoinAction
CampsiteEditorView | Form to register or edit a campsite, with address geocoding and tag selection. | CampsiteManagementController, TagSelector
CampsiteOwnerView | Owner dashboard with campsite list, register button, sent notifications, and message shortcut. | CampsiteOwnerController, MessagingController
OwnerCampsiteView | Lists the owner's campsites. | OwnerCampsitesViewModel
OwnerCampsiteReservationsView | Owner reservation list by view, with reject and a booked-dates calendar. | OwnerCampsiteReservationsViewModel, ReservationCard, BookedDatesCalendar
OwnerLotteryView | Lists, creates, and edits owner lotteries. | OwnerLotteriesViewModel, CreateLotteryScreen, EditLotteryScreen
CreateLotteryScreen / EditLotteryScreen | Lottery form: collaborators, campsites, name, periods, winners, and capacity. | LotteryForm, LotteryViewModel, CreateLotteryViewModel, DateField
LotteryWaitlistView | Owner waitlist: entrant list with status filter, manual draw, auto draw, and notify-waitlist dialog. | DrawController, NotificationRepository, LotteryRepository, LotteryEntry, EntrantStatus
EntrantLotteryView | Shows open lotteries and won lotteries, with details. | EntrantLotteriesViewModel, BookingRepository
BookingScreen | Winner flow: choose campsite, guests, and dates, accept rules, book, decline, and view confirmation. | BookingViewModel, ReservationConfirmation, PolicyAcceptanceText
TripsView | Entrant's active and past reservations. | ReservationRepository, Reservation, PolicyAcceptanceText
NotificationView | Notification inbox with read and unread state. Winner notifications open booking. Owners also see sent notifications. | NotificationController, NotificationRepository, AppNotification
MessagingView | Contact list and send-message dialog. | MessagingController, MessageContact
EntrantProfileView | Edit profile and photo, toggle notifications, view policies, and delete the profile. | ProfileController, UserProfile
EntrantRatingView | Star and text review form. | AdminRatingController, CampsiteRepository, Rating
AdminRatingView | Lists ratings. Admins can remove them. | AdminRatingController, RatingCard
QrScreenView | Scans a campsite QR code with ML Kit and navigates to the campsite. | Google code scanner, Campsite details route
AdminDashboardView | Admin home with stat cards and browse links to campsites, profiles, images, and logs. | SearchController, Role
ModerationView | Admin browse list of campsites, profiles (with ban filter), and images. | SearchController, AdminCampsiteCard, AdminProfileCard, ImageCard
ConfirmationView | Admin review and removal of a campsite, profile (ban or delete), or image. | CampsiteRepository, UserRepository, CampsiteManagementController, ProfileController
AdminNotificationView | Admin log of all notifications and messages. | AdminNotificationController, AppNotification
BanNoticeScreen | Shows banned users their ban reason. | UserProfile.banCheck
CampsiteCard / AdminCampsiteCard / AdminProfileCard | Reusable summary cards (name, location, occupancy, rating, image). | Campsite, UserProfile, CampsiteImage
RatingCard / StarDisplay | Read-only rating card with an optional admin remove button. | Rating, AdminRatingView
PolicyAcceptanceText | Standard text showing when rules were accepted. | Reservation, BookingScreen, TripsView, OwnerCampsiteReservationsView
DateFormat (helper) | DateField date-picker input and date range label formatting. | DateRange, EntrantDashboardView, LotteryScreen