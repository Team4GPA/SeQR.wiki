# CRC CARDS

## Main Classes
### Organizer
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Create new event and a QR code for attendee check in | Attendee |
 | View list if attendees who have checked in | Profile |
 | Send notifications to attendees | ProfilePicture |
 | Upload event poster | QRCodeGenerator |
 | Gather and store real-time attendance | QRCodePromotionGenerator |  
 | Generate and display alerts for attendance milestones | Event |
 | Share a QR code to other apps | EventPoster |
 | Generate unique QR code that links to event description and poster in app | CheckIn |
 | Display where users are checking in from |Notification|
 | Track and display how many times an attendee has checked into an event | |
 | Disable Geolocation Tracking | |

### Attendee
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Scan QR code to check in | Event |  
 | Upload and remove Profile pictures | Profile | 
 | Generate profile picture from profile name | ProfilePicture | 
 | Update profile information | announcement | 
 | Receive and Display push notifications | Notification | 
 | Get and display event details and announcements |   | 
 | Disable Geolocation Tracking |  | 

### Administrator
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Remove Events | Profile |
 | Remove profiles | ProfilePicture |
 | Remove images | ProfileDB |
 | Get and display events to browse | Event |
 | Get and display profiles to browse | EventPoster |
 | Get and display images to browse | EventDB |

### MainPageActivity
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Display the home page layout of the app| Event |  
 | Link to the pages of creating, viewing and editing event| Profile | 
 | Link to the profile page| Notification| 
 | Link to the notification pop up | Organizer | 
 || Attendee|
 || Administrator|

## App Functionality Classes
### Profile
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Store attendee information (name, homepage, contact info) | Attendee |
 | Upload and remove profile pictures | Administrator|
 | Generate profile picture from profile name | ProfilePicture |
 | | ProfileDB |
 | | Organizer |

### ProfilePicture
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Upload and remove profile pictures | Attendee |
 | Generate profile pictures from profile name | Administrator |
 | | Profile |
 | | ProfileDB |

### ProfileDB
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 |Create a new profile with a profile name, homepage, contact information, and profile picture in the Firebase Firestore database | Profile |
 | Update the values of a profile in the Firebase Firestore database | ProfilePicture |
 | Read the values of a profile in the Firebase Firestore database | Administrator |
 | Delete a profile in the Firebase Firestore database | |

### Event
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Store event details | EventPoster |
 | Store attendee list | EventDB |
 | Update check in status | Organizer |
 | Store Event Poster| Attendee |
 | | Administrator |

### EventPoster
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Store and manage event posters| Event |
 | | EventDB |
 | | Organizer |

### EventDB
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Create a new event with a event name,description, and event poster in the Firebase Firestore database | EventPoster | 
 | Update the values of an event in the Firebase Firestore database | Event | 
 | Read the values of an event in the Firebase Firestore database | | 
 | Delete an event in the Firebase Firestore database | | 
 | Store announcement| |
 | Store milestone| |

### QRCodeGenerator
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Generate a QR code for event check-in | Event |
 | | Attendee |
 | | Organizer|

### QRCodePromotionGenerator
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Generate a QR code that link to an event description and poster in the app | Event |
 | | Event Poster |
 | | Organizer |

### Milestone
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Show the milestone| Organizer |  
 | Can be sent to organizer as a Notification| Notification | 

### Announcement
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Can be created by the organizer| Organizer |  
 | Represent an announcement| Notification | 
 | Can be sent to attendee as a Notification|Attendee|

### Notification
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Can be created by the organizer| Organizer |  
 | Can be sent to both attendee and organizer| Attendee | 
 | Can involve milestone| Milestone| 
 | Can involve announcement| Announcement | 
 ||ReceiveNotification|

### ReceiveNotification
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Receive a notification from FireBase Cloud Messaging and display it to attendees | Attendee |
 ||Notification|
 ||Organizer|

### CheckIn
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Update the list of check-in's with a new check-in that includes an attendee's name, location, and time of check-in | CheckInDB |
 | Display how many times an attendee has checked into an event | Organizer |
 | | Attendee |
 | | Event |
### CheckInDB
 | Responsibilities | Collaborators |
 | ---------------- | ------------- |
 | Create a new check-in with a profile name, location, and time of check-in in the FireBase Firestore database | CheckIn |
