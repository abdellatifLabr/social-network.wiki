# Comments

# Create

```graphql
mutation {
  createComment (
    input: {
      postId: 2,
      content: "This is my comment"
    }
  ) {
    success
    errors
    comment {
      pk
      content
      createdAt
    }
  }
}
```

# Update

```graphql
mutation {
  updateComment (
    input: {
      id: 1,
      content: "This is my comment EDITED!!"
    }
  ) {
    success
    errors
    comment {
      pk
      content
      createdAt
    }
  }
}
```

# Delete

```graphql
mutation {
  deleteComment (
    input: {
      id: 1
    }
  ) {
    success
    errors
  }
}
```