``` js
store = {
    Songs: {
        allSongs: {
            [songId]: {
                id,
                userId,
                albumId,
                title,
                description,
                url,
                createdAt,
                updatedAt,
                previewImage,
            },
        },
        currentSong: {
            id,
            userId,
            albumId,
            title,
            description,
            url,
            createdAt,
            updatedAt,
            previewImage,
            Album: {
                id,
                title,
                previewImage
            },
        },
    },

    oneSong: {
        [songId]: {
            id,
            userId,
            albumId,
            title,
            description,
            url,
            createdAt,
            updatedAt,
            previewImage,
            Artist: {
                id,
                username,
                previewImage
            },
            Album: {
                id,
                title,
                previewImage
            },
        },
    },
    Comments: {
        allComments: {
            [commentId]: {
                id,
                songId,
                userId,
                body,
                createdAt,
                updatedAt,
            },

        },
        oneComment: {
            [commentId]: {
                userId,
                songId,
                createdAt,
                updatedAt,
                body,
            },
            User: {
                id,
                username,
            },
        }
    }
}
```