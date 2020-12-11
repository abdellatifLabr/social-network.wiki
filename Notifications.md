# Notifications

# Create

```graphql
mutation {
  createNotification(
    input: {
      commentId: 2 # or likeId or followId
    }
  ) {
    success
    errors
    notification {
      pk
      author {
        fullName
      }
    }
  }
}
```

# Delete

```graphql
mutation {
  deleteNotification(
    input: {
      id: 1
    }
  ) {
    success
    errors
  }
}
```

# Read

```graphql
{
  myNotifications {
    edges {
      node {
        pk
        author {
          fullName
        }
        follow {
          pk
        }
        comment {
          pk
        }
        comment {
          pk
        }
        createdAt
      }
    }
  }
}
```

# Subscribe

```graphql
subscription {
  notificationSubscription(
    token: "<User Authentication token>"
  ) {
    notification {
      author {
        fullName
      }
      follow {
        pk
      }
      like {
	pk
      }
      comment {
	pk
      }
      createdAt
    }
  }
}
```