# Posts

# Create

```graphql
mutation {
  createPost (
    input: {
      title: "Title",
      body: "This is the body"
    }
  ) {
    success
    errors
    post {
      title
      body
    }
  }
}
```

# Update

```graphql
mutation {
  updatePost (
    input: {
      id: 1,
      title: "The Best Title"
    }
  ) {
    success
    errors
    post {
      pk
      title
      body
    }
  }
}
```

# Delete

```graphql
mutation {
  deletePost (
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
  posts {
    edges {
      node {
        pk
        title
        body
        likes {
          edges {
            node {
              user {
                fullName
              }
            }
          }
        }
        comments {
          edges {
            node {
              user {
                fullName
              }
              content
            }
          }
        }
      }
    }
  }
}
```