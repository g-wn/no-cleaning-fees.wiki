```js
const state = {
  session: {
    user: {
      id,
      firstName,
      lastName,
      username,
      email
    }
  },

  // Global state to control whether or not certain modals are shown, regardless of whether their trigger is in a dropdown.
  modal: {
    showLoginModa: Boolean,
    showSignupModal: Boolean,
    showCurrentUserSpotsModal: Boolean,
    showCurrentUserReviewsModal: Boolean,
    showAddReviewModal: Boolean
  },

  // Spots are organized into allSpots, spotDetail (the current spot being viewd), and currentUserSpots.
  spots: {
    allSpots: {
      spotId: {
        id,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        avgRating,
        previewImage
      }
    },
    spotDetail: {
      id,
      ownerId,
      address,
      city,
      state,
      country,
      lat,
      lng,
      name,
      description,
      price,
      createdAt,
      updatedAt,
      avgStarRating,
      SpotImages: [id, url, preview],
      Owner: {
        id,
        firstName,
        lastName
      }
    },
    currentUserSpots: {
      spotId: {
        id,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        avgRating,
        previewImage
      }
    }
  },

  // Reviews are organized into spotReviews and currentUserReviews.
  reviews: {
    spotReviews: {
      reviewId: {
        id,
        spotId,
        userId,
        firstName,
        review,
        stars,
        createdAt,
        updatedAt,
        User: {
          id,
          firstName,
          lastName
        },
        reviewImages: [
          url,
          preview
        ]
      }
    },
    currentUserReviews: {
      reviewId: {
        id,
        spotId,
        userId,
        firstName,
        review,
        stars,
        createdAt,
        updatedAt,
        User: {
          id,
          firstName,
          lastName
        },
        Spot: {
          id,
          ownerId,
          address,
          city,
          state,
          country,
          lat,
          lng,
          name,
          price,
          previewImage
        },
        ReviewImages: [
          {
            id,
            url
          }
        ]
      }
    }
  }
};
```
