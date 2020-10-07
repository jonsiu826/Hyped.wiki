entities: {
    sneakers: {
      1: {
        id: 1,
        name: "Air Jordan 6 Retro 'Defining Moments' 2020",
        description: "Released in April 2020, the Air Jordan 6 Retro 'Defining Moments' 2020 brings back the 
        classed-up colorway last seen in 2006...",
        releaseDate: "2020-04-18",
        sku: "CT4954 007",
        brand: "Air Jordan",
        upperMaterial: "Nubuck",
        mainColor: "Black",
        colorway: "Black/Metallic Gold",
        designer: "Tinker Hatfield"  
        silhouette: "Air Jordan 6",
        technology: "Air", 
        category: "Lifestyle"
      },
      2: {
        id: 2,
        name: "Air Jordan 11 Retro 'Bred' 2019",
        description: "The Air Jordan 11 Retro 'Bred' 2019 brings back an original colorway initially debuted in 
        1995...",
        releaseDate: "2019-12-14",
        sku: "378037 061",
        brand: "Air Jordan",
        upperMaterial: "Patent Leather",
        mainColor: "Red",
        colorway: "Black/White/Varsity Red",
        designer: "Tinker Hatfield"  
        silhouette: "Air Jordan 11",
        technology: "Air", 
        category: "Lifestyle"
      },
    },
    listings: {
      23: {
        id: 23,
        sneakerId: 1,
        size: 10.5,
        price: 350,
        condition: "New"     
      },
      45: {
        id: 45,
        sneakerId: 2,
        size: 9.0,
        price: 250,
        condition: "New"     
      },
      55: {
        id: 55,
        sneakerId: 2,
        size: 8.5,
        price: 280,
        condition: "New"
        }     
      },
    users: {
      12: {
        id: 12,
        email: "thelastdance@goat.com"        
      },
      21: {
        id: 21,
        email: "mjthegoat@realones.net"
      },
      36: {
        id: 36,
        email: "mixteam@wetball.org"
      }
    },
    shoppingCart: {
      1: {
        userId: 23,
        listingId: 42,
      },
      2: {
        userId: 24,
        listingId: 45,
      },
      3: {
        userId: 12,
        listingId: 21,
      }
      4: {
        userId: 36,
        listingId: 28,
      }
      5: {
        userId: 19,
        listingId: 93,
      }
    }
  },
  session: { currentUserId: 23 },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination. Please try again."]
  }
}