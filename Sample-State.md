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
        silhouette: "Air Jordan 13",
        main_color: "Black",
        designer: "Tinker Hatfield"
        description: "The Air Jordan 13 Retro ‘Lucky Green’ makes use of a familiar design that calls to
        mind Ray Allen coveted Air Three-Point Record PE from 2011.",  
        image_url: "hegotgame.img"
      },
    2: {
        id: 2,
        name: "Air Jordan 1 Retro High 'Toyko Bio Hack',
        brand: "Air Jordan",
        releaseDate: "2020-09-04",
        colorway: "Baroque Brown/Brown/Black/Laser Orange",
        technology: "Air", 
        category: "Lifestyle"
        silhouette: "Air Jordan 1",
        main_color: "Multi-Color",
        designer: "Peter Moore"
        description: "Inspired by Japan’s capital city, the Air Jordan 1 Retro High ‘Tokyo Bio Hack’ features color 
        blocking that recalls Undefeateds Nike Dunk High NL collaboration from 2005.",  
        image_url: "midrangemaxed.jpg"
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
    reviews: {
      3: {
        id: 3,
        product_id: 1,
        user_id: 11,
        ratings: 8,
        description: "Rocked these for a pickup game, gave me a +5 to my jumpshot rating"     
      },
      8: {
        id: 8,
        product_id: 2,
        user_id: 25,
        rating: 3,
        description: "Shoes came with a giant crease on the left shoe, so much for DS"     
      },
   
    },
    tags: {
      30: {
        id: 30,
        category: "Life Style",
        silhouette: "Air Jordan 1",
        main_color: "black",
        brand: "Air Jordan",
      },
      21: {
        id: 21,
        category: "Life Style",
        silhouette: "Air Jordan 13",
        main_color: "multi-color",
        brand: "Air Jordan",
      },
    }
   taggings: {
      10: {
        id: 10,
        tag_id: 30,
        product_id: 1,
      },
      13: {
        id: 13,
        tag_id: 21,
        product_id: 2,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination. Please try again."]
    purchase: ["Item is not available for purchase. Please view our other selections."]
  },
  session: { currentUserId: 2 }
 }
}
