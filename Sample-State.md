```javascript 
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "Holiday Choice",
        description: "Best Apartment in North Semisphere",
        hostId: 1,
        address: "180 Geary st. San Francisco, CA 94115",
        lat: 40.726,
        long: -73.991,
        price: 100,
        numBeds: 3,
        hasWifi: true,
        hasAC: true
      },
      2: {
        id: 2,
        title: "AirBbB award 2021",
        description: "Bookmark this place now!",
        hostId: 2,
        address: "180 Geary st. San Francisco, CA 94115",
        lat: 40.726,
        long: -73.991,
        price: 200,
        numBeds: 3,
        hasWifi: true,
        hasAC: true
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Ziyuan",
        lastName: "Han",
        email: "ziyuan.han@gmail.com",
        imgUrl: "airbbb.com/user/photos/1"       
      },
      2: {
        id: 2,
        firstName: "Steve",
        lastName: "Jobs",
        email: "steve.jobs@gmail.com",
        imgUrl: "airbbb.com/user/photos/2"
      }
    },
    bookings: {
      1: {
         id: 1, 
         userId: 2,
         listingId: 1,
         checkinDate: 2022-12-22,
         checkoutDate: 2022-12-31,
         numGuests: 3,
         totalCost: 1000
      }
    },
    reviews: {
      736: {
            id: 736,
            body: 'I had a wonderful time, the host was wonderful to work with!',
            rating: 4.833,
            guestId: 1,
            listingId: 27,
            cleanliness: 5,
            communication: 5,
            checkin: 5,
            accuracy: 5,
            location: 4,
            value: 5
           },
      427: {
            id: 468,
            body: 'It was alright',
            rating: 4.833,
            guestId: 6,
            listingId: 6,
            cleanliness: 5,
            communication: 5,
            checkin: 5,
            accuracy: 5,
            location: 4,
            value: 5
          }
       }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    searchForm: ["Please complete all selections"],
  },
  session: { 
    userId: 1
 }
} 
```
