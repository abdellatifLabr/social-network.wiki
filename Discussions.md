# Discussions

# Discussion

## Create

```graphql
mutation {
  createDiscussion(
    input: {
      receiverId: 4 # receiver user id
    }
  ) {
    success
    errors
    discussion {
      sender {
        fullName
      }
      receiver {
        fullName
      }
      createdAt
    }
  }
}
```

## Read

```graphql
query {
  discussion(id: "RGlzY3Vzc2lvbk5vZGU6Mg==") {
    messages {
      edges {
        node {
          user {
            fullName
          }
          message
          createdAt
        }
      }
    }
  }
}

# OR

query {
	discussions {
		edges {
			node {
				pk
				id
				sender {
					fullName
				}
				receiver {
					fullName
				}
			}
		}
	}
}
```

## Subscribe

```graphql
subscription {
  discussion(
    discussionId: 2,
    token: "<user authentication token>"
  ) {
    success
    errors
    message {
      user {
        fullName
      }
      message
      createdAt
    }
  }
}
```

# Message

## create

```graphql
mutation {
  createMessage (
    input: {
      discussionId: 2,
      message: "hi there!"
    }
  ) {
    success
    errors
    message {
      pk
      message
      user {
        fullName
      }
    }
  }
}
```

## Delete

```graphql
mutation {
  deleteMessage (
    input: {
      id: 2
    }
  ) {
    success
    errors
  }
}
```