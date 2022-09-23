store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  reviews: {
    spotReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
      },
    },
    userReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
      },
    },
  }