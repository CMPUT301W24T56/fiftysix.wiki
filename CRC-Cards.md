# Used by Multiple User Types (Admin, Attendee, Organizer)

## Event
| Responsibilities | Collaborators |
|---|---|
| View and Store event data. | Organizer |
| Creating and editing events permitted for Organizer. | Attendee |
| Keeps track of attendees at the event and who the event organizer is. | OrganizerEventAttendance |
| The event has an admission QR code for attendees to check-in. | CheckInQRCode |
| Created events are added to Active events and can be deleted. | ActiveEvents |

## ActiveEvents
| Responsibilities | Collaborators |
|---|---|
| Store all active events. | Event |
| Allow browsing of all active events. | Attendee |
| Edit and delete events depending on user type. | Organizer |
|---| Administrator |

## Poster
| Responsibilities | Collaborators |
|---|---|
| Event poster to provide visual information to attendees. | Event |
| Can be created by the event organizer. | Organizer  |
| Can be viewed by attendee. | Attendee |
| Images stored/accessed by AdminImages. | AdminImages |
| Can be viewed by an attendee after scanning QR. | PromotionQRCode |

## CheckInQRCode
| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code for attendee check-ins. | Event |
| Scan the QR code to check-in to the event.  | Organizer  |
| Share a generator QR code image with other apps so I can email or update other documents with the QR code. | Attendee |

## PromotionQRCode
| Responsibilities | Collaborators |
|---|---|
| Generate a unique promotion QR code that links to the event description and event poster in the app. | Poster  |
| Scan QR code to receive event promotional data | Attendee |
| Share a generator QR code image with other apps so I can email or update other documents with the QR code. | Organizer |
|---| Event |

# Attendee

## Attendee
| Responsibilities | Collaborators |
|---|---|
| Has a profile they can view\edit. | Profile |
| Can View event details and announcements within the app event. | Event |
| Can enable/disable geolocation tracking. | Geolocation |
| Check into an event by scanning the provided QR code. | CheckInQRCode |
| Recieve push notifications from event organizers. | Notification |
| Can log in without username or password (Use device ID). |---|

## Profile
| Responsibilities | Collaborators |
|---|---|
| Will deterministically select attendee profile picture based on name. | Attendee |
| Can upload a selected profile Image. | ActiveProfiles |
| Can update name and contact info. |---|
| Can remove profile picture. |---|
| Profile images stored/accessed by AdminImages. | AdminImages |

## Geolocation
| Responsibilities | Collaborators |
|---|---|
| Record and store user's geolocation data. | Map |
| Can enable and disable geolocation tracking. | Attendee |



# Organizer

## Notification
| Responsibilities | Collaborators |
|---|---|
| Send notifications to all attendees, from the event organizer. | ActiveProfiles |
| Store data regarding notification messages. | Organizer |

## Organizer
| Responsibilities | Collaborators |
|---|---|
| Create a new event and generate a unique QR code for attendee check-ins. | CheckInQRcode |
| Reuse an existing QR code for attendee check-ins. |---|
| View the list of attendees who have checked in to my event. | Event |
| Send notifications to all attendees through the app. | Notification |
| Upload an event poster to provide visual information to attendees. | Poster |
| Share a generator QR code image to other apps so I can email or update other documents with the QR code. | --- |
| Create a new event and generate a unique promotion QR code that links to the event description and event poster in the app. | PromotionQRCode |
| View all info from OrganizerEventAttendance. | OrganizerEventAttendance |

## OrganizerEventAttendance
| Responsibilities | Collaborators |
|---|---|
| View the list of attendees checked into the current event. | Event |
| Live update of attendee check-ins, send alerts for certain milestones. | Attendee |
| See how many times an attendee has checked into an event. | Organizer |
| See on a map where users are checking in from. | Map |

## Map
| Responsibilities | Collaborators |
|---|---|
| Display the geolocation of the attendee admission location on a map to the organizer. | Attendee |
| Plot geolocation on the map. | OrganizerEventAttendance |
| --- | Event |
|---| Geolocation |
|---| Organizer |

# Administrator

## Administrator
| Responsibilities | Collaborators |
|---|---|
| Be able to remove events. | ActiveEvents |
| Be able to remove profiles. | ActiveProfiles |
| Be able to remove images. | AdminImages |
| Be able to browse events. |---|
| Be able to browse profiles. |---|
| Be able to browse images. |---|

## AdminImages 
| Responsibilities | Collaborators |
|---|---|
| Database collection of all images on the app. | Administrator |
| Can browse and remove any image. |---|   

## ActiveProfiles
| Responsibilities | Collaborators |
|---|---|
| Organized database of all active attendee profiles. | Profile |
| Can view all profiles. | Administrator |
| Can remove selected profiles. |---|
    