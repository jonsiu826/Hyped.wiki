```js
entities: {
    product: {
      1: {
        id: 1,
        name: "Air Jordan 13 Retro 'Lucky Green' 2020",
        brand: "Air Jordan",
        releaseDate: "2020-04-18",
        colorway: "Black/Metallic Gold",
        technology: "Air", 
        category: "Lifestyle"
        type/silhouette: "Air Jordan 6",
        main_color: "Black",
        designer: "Tinker Hatfield"
        description: "The Air Jordan 13 Retro ‘Lucky Green’ makes use of a familiar design that calls to
        mind Ray Allen’s coveted Air ‘Three-Point Record’ PE from 2011.",  
      },
    2: {
        id: 2,
        name: "Air Jordan 1 Retro High 'Toyko Bio Hack',
        brand: "Air Jordan",
        releaseDate: "2020-09-04",
        colorway: "Baroque Brown/Brown/Black/Laser Orange",
        technology: "Air", 
        category: "Lifestyle"
        type/silhouette: "Air Jordan 1",
        main_color: "Multi-Color",
        designer: "Peter Moore"
        description: "Inspired by Japan’s capital city, the Air Jordan 1 Retro High ‘Tokyo Bio Hack’ features color blocking that 
 recalls Undefeated’s Nike Dunk High NL collaboration from 2005.",  
      },
    },
     users: {
      11: {
        id: 11,
        username: "shoehead123"        
      },
      25: {
        id: 25,
        username: "sliponvans4lyfe"
      },
    listings: {
      3: {
        id: 3,
        product_id: 1,
        price: 450,
        size: 8.5,
        condition: "Used"     
      },
      8: {
        id: 8,
        product_id: 2,
        price: 300,
        size: 9.5,
        condition: "New"     
      },
   
    },
    shoppingCart: {
      1: {
        user_id: 2,
        product_id: 8,
      },
      2: {
         user_id: 3,
        product_id: 4,
      },
      3: {
         user_id: 13,
        product_id: 12,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination. Please try again."]
  },
  session: { currentUserId: 7 }
 }
}
