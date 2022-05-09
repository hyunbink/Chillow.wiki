# Sample State

```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        type: "house",
        address: "5115 Challenger Ave",
        city: "Bakersfield",
        zip_code: 93312,
        state: "CA",
        latitude: 35.40634,
        longitude: -119.13391,
        sqft: 2720,
        beds: 4,
        baths: 3,
        rent-price: 3300,
        sale-price: 0,
        date_available: 05.08.2022,
        lease_length: 12,
        sale: false,
        rent: true,
        owner_id: 11
      },
      2: {
        id: 1,
        type: "house",
        address: "4327 Vaughn Ave",
        city: "Merced",
        zip_code: 95341,
        state: "CA",
        latitude: 37.29859,
        longitude: -120.56535,
        sqft: 1961,
        beds: 4,
        baths: 3,
        rent-price: 0,
        sale-price: 1100000,
        date_available: 05.08.2022,
        lease_length: 0,
        sale: true,
        rent: false,
        owner_id: 25
      }
    },
    users: {
      11: {
        id: 11,
        email: "joey@gmail.com"
      },
      25: {
        id: 25,
        email: "sarah@yahoo.com"
      }
    },
    favorites: {
      1: {
        id: 1,
        user_ids: [25],
        listing_id: 1
      },
      2: {
        id: 1,
        user_id: [],
        listing_id: 2
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    sessionErrors: ["Invalid email/password combination"],
    listingsForm: ["listing information cannot be blank"],
    search: ["Address is out of bounds or doesn't exist"]
  },
  session: { currentUserId: 11 }
}