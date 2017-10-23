> {
>  entities: {
>    // add bookings join table
>    listings: {
>      1: {
>        id: 1,
>        title: "Private room",
>        host_id: 10,
>          // integer, foreign key to users
>        availability: 10/20/2017, 10/25/2017,
>          // date the listing is available
>        image_url: "muscache.com/im/pictures/90157089",
>        price: 85,
>          // integer
>        location: "Los Angeles, California",
>        guests: 4,
>          // integer
>        bedrooms: 2,
>          // integer
>        beds: 2,
>          // integer
>        bath: 2
>          // integer
>      },
      2: {
        id: 2,
        title: "Full house",
        host_id: 5,
          // integer, foreign key to users
        availability: 10/30/2017, 10/31/2017,
          // date the listing is available
        image_url: "muscache.com/im/pictures/90157070",
        price: 250,
          // integer
        location: "San Fransisco, California",
        guests: 8,
          // integer
        bedrooms: 5,
          // integer
        beds: 4,
          // integer
        bath: 3
          // integer
      },
      3: {
        id: 3,
        title: "Full apartment",
        host_id: 7,
          // integer, foreign key to users
        availability: 12/20/2017, 12/29/2017,
          // date the listing is available
        image_url: "muscache.com/im/pictures/90157070",
        price: 105,
          // integer
        location: "New York, New York",
        guests: 2,
          // integer
        bedrooms: 1,
          // integer
        beds: 1,
          // integer
        bath: 1
          // integer
      }
    },
    users: {
      1: {
        id: 1,
        email: "khcoppa@gmail.com",
        password_digest: ddakl232i,
        session_token: 1000000,
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x.jpg",
        booked_listing_ids: [3]
          // array of booked listings (trips)
      }
      4: {
        id: 4,
        email: "hank.frerson@gmail.com",
        password_digest: jjireu385f,
        session_token: 1000001,
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/2x.jpg",
        booked_listing_ids: []
          // array of booked listings (trips)
      },
      8: {
        id:8,
        email: "buckethunter8@gmail.com",
        password_digest: liemnfgj475,
        session_token: 1000002,
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/3x.jpg",
        booked_listing_ids: [1,2]
          // array of booked listings (trips)
      }
    }
    reviews: {
      1: {
        id: 1,
        title: "New York Apartment",
        body: "Great apartment!",
        author_id: 1,
          // foreign key to users
        listing_id: 3
          //foreign key to listings
      },
      2: {
        id: 2,
        title: "Full house is bad",
        body: "Terrible house!",
        author_id: 7,
          // foreign key to users
        listing_id: 5
          //foreign key to listings
      }
    }
  },
  ui: {
    // drop-downs
    current_user_profile: true/false,
    matching_search_results: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: {
    id:7,
    email: "buckethunter8@gmail.com",
    session_token: 1000002,
    img_url: "http://maxpixel.freegreatpicture.com/static/photo/3x.jpg",
    booked_listing_ids: []
      // array of booked listings (trips)
  }
}