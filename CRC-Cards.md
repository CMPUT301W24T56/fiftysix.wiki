

## Event
| Responsibilities | Collaborators |
|---|---|
||---|
 

## Poster
| Responsibilities | Collaborators |
|---|---|


## QRCode
| Responsibilities | Collaborators |
|---|---|

## QRCode
| Responsibilities | Collaborators |
| Generate QRCode |---|

## Geolocation
| Responsibilities | Collaborators |
|---|---|
| Record and store users Goe location data |---|

## Map
| Responsibilities | Collaborators |
|---|---|
| Display geolocation of attendee admission location | Geolocation |
| Get saatilite map data from api | --- |

# Attendee

## Attendee
| Responsibilities | Collaborators |
|---|---|
| Has a profile they can view\edit | profile |
| Can event details and announcements within the app event | Event |
| Can enable/disable geolocation tracking | Geolocation |
| Check into an event by scanning the provided QR code | QRCode |
| Can log in without username or password |---|
| Recieve push notifications from event organizers |---|
| View event details and announcements within the app |---|

## Profile
| Responsibilities | Collaborators |
|---|---|
| Will deterministically select attendee profile picture based on name |---|
| Can upload a selected profile Image |---|
| Can update name and contact info |---|
| Can remove profile picture |---|

## ActiveProfiles
| Responsibilities | Collaborators |
|---|---|
| Organized database of all active attendee profiles | Profile |
| Can view all profiles |---|
| Can remove selected profiles |---|
| Can remove selected profile images |---|




# Organizer

## Notification
| Responsibilities | Collaborators |
|---|---|
| Send notifications | Collaborators |

## Organizer
| Responsibilities | Collaborators |
|---|---|
| Create a new event and generate a unique QR code for attendee check-ins |---|
| Reuse an existing QR code for attendee check-ins |---|
| View the list of attendees who have checked in to my event. |---|
| Send notifications to all attendees through the app. |---|
| Upload an event poster to provide visual information to attendees. |---|
| Track real-time attendance and receive alerts for important milestones. |---|
| Share a generator QR code image to other apps so I can email or update other documents with the QR code. |---|
| Create a new event and generate a unique promotion QR code that links to the event description and event poster in the app. |---|
| See on a map where users are checking in from. |---|
| See how many times an attendee has checked into an event.| ---|



## Administrator
| Responsibilities | Collaborators |
|---|---|
| Be able to remove events |---|
| Be able to remove profiles |---|
| Be able to remove images |---|
| Be able to browse events |---|
| Be able to browse profiles |---|
| Be able to browse images |---|
                