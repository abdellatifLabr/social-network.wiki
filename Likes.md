# Likes

# Create

```graphql
mutation {
  createLike (
    input: {
      postId: 2
    }
  ) {
    success
    errors
    like {
      pk
      post {
        pk
      }
    }
  }
}
```

# Delete

```graphql
mutation {
  deleteLike (
    input: {
      id: 1
    }
  ) {
    success
    errors
  }
}
```