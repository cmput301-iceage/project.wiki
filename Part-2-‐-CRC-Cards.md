## **User**
| Responsibilities | Collaborators |
| --- | --- |
| Gets account data | Notification
| Enter lottery | Campsite owner
| get/remove reservation | messaging
| Receive notification | Campsites
| Get conversations | QRCode
| Message campsite owner | Map
| Use QR code | Profile Pic
| Search/Filter campsites | Database
| Update profile pic |

## **CampsiteOwner \<\<extend User\>\>**
| Responsibilities | Collaborators |
| --- | --- |
| Holds account data (like user) | Database
| Holds list of owned campsites | Campsite
| Modify list of owned campsites | Lottery
| Host lottery / assign lottery dates | 


## **Campsite Admin \<\<extend User\>\>**
| Responsibilities | Collaborators |
| --- | --- |
| Delete user profiles | Photos
| Delete Campsites | Notifications
| Delete photos | User Profiles
| Review notifications | Message
| Review messages | Campsites
|                | Database


## **LotteryWaitlist**
| Responsibilities | Collaborators |
| --- | --- |
| Draw winners after expiry | Camper
| Work with Notification to send notifications | Notification
| Reserves Booking | Campsite Owner
| | Booking

## **Campsite**
| Responsibilities | Collaborators |
| --- | --- |
| Holds the campsites details | User
| | CampsiteOwner
| | Admin
| | QRCode
| | Rating


## **Notification**
| Responsibilities | Collaborators |
| --- | --- |
| Notify users | User
| Holds timestamp of notif | CampsiteOwner
| Holds content of notif | Admin


## **Booking**
| Responsibilities | Collaborators |
| --- | --- |
| Holds userId of booking | User
| References campsite booked | Campsite
| Duration of booking | Date
| Start date/time, end date/time |

## **QRCode**
| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code that sends User to campsite details | Campsite
| | CampsiteOwner
| | User


## **PhotosDB**
| Responsibilities | Collaborators |
| --- | --- |
| Store photos in firestore db | Campsite
| Remove photos in firestore db | Campsite Owner
| Provide photos from db to UI | Admin
| | User

## **UserDB**
| Responsibilities | Collaborators |
| --- | --- |
| Manage users in firestore db | Campsite
| Provide photos from db to UI | CampsiteOwner
|  | Admin
| | User
| | Booking

## **Location**
| Responsibilities | Collaborators |
| --- | --- |
| Holds a 'geolocation' that can be used to show campsites on map | Campsite
| Have it be openable in any maps app |


## **Rating**
| Responsibilities | Collaborators |
| --- | --- |
| Associate ratings with the relevant campsite | User
| Record user ratings for campsites | Campsite




