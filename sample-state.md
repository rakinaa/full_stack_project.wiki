```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "joe",
        uploadedPhotoIds: [2, 6],
        ownedAlbumIds: [1, 3]
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 1,
        photoId: 1,
        body: "first"
      }
    },
    photos: {
      1: {
        id: 1,
        userId: 1
      }
    },
    photoAlbums: {
      1: {
        id: 1,
        userId: 1
      }
    },
    albumInclusions: {
      1: {
        id: 1,
        photoId: 1,
        albumId: 1
      }
    },
    tags: {
      1: {
        id: 1,
        name: "buildings"
      }
    },
    taggedPhotos: {
      1: {
        id: 1,
        tagId: 1,
        photoId: 1
      }
    },
    taggedAlbums: {
      1: {
        id: 1,
        tagId: 1,
        albumId: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: "login"
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```