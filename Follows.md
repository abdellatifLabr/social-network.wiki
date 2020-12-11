# Follows

# Create

```graphql
mutation {
  createFollow(
    input: {
      followedId: 1
    }
  ) {
    success
    errors
    follow {
      pk
      id
      follower {
        fullName
      }
      followed {
        fullName
      }
      createdAt
    }
  }
}
```

# Delete

```graphql
mutation {
  deleteFollow(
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
  me {
    followers {
      edges {
        node {
          follower {
            fullName
          }
        }
      }
    }
  }
}
```