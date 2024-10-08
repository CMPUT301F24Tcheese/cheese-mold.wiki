### User
| Responsibilities        | Collaborators | 
| ------------------------|---------------| 
| Keeps user name         |               | 
| Keeps user email        |               |  
| Keeps user phone number |               |
| Keeps user role         |               |

### Event
| Responsibilities        | Collaborators | 
| ------------------------|---------------|
| Keep event organizer information | User | 
| Keep other event information  |               | 
| Keep a waiting list for interested user | User |  
| keep a list of entrants selected through lottery | User, Lottery |
| Keep a list of confirmed users | User |
| Keep a list on cancelled user | User |
| Keep QR code and its data | QRcode |

### RecCentre
| Responsibilities        | Collaborators | 
| ------------------------|---------------|
| Keep center creator information | User | 
| Keep other center information |               | 
| Keep a list of all the events in that center | Event |

### Lottery 
| Responsibilities        | Collaborators | 
| ------------------------|---------------| 
| Select random user as an attendee | User | 

### QRcode
| Responsibilities        | Collaborators | 
| ------------------------|---------------| 
| Generate QR code for an event | Event | 

### FirebaseDB
| Responsibilities        | Collaborators | 
| ------------------------|---------------| 
| Store user data | User |
| Store event data | Event |
| Store rec center data | RecCentre | 
    