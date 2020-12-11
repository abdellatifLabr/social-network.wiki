# Users

## Register

```graphql
mutation {
  register(
    email: "",
    username: "",
    fullName: "",
    password1: "",
    password2: "" # confirm
  ) {
    success
    errors
    token
    refreshToken
  }
}
```

## Login

```graphql
mutation {
  tokenAuth(
    username: "", # or email
    password: ""
  ) {
    success
    errors
    token
    refreshToken
  }
}
```

### Update User

```graphql
mutation {
  updateUser(
    input: {
      fullName: "",
      username: "",
      email: "",
      isOnline: true
    }
  ) {
    success
    errors
    user {
      email
      username
      fullName
    }
  }
}
```

### My Info

```graphql
{
  me {
    id
    pk
    email
    username
    fullName
    image
    cover
  }
}
```

### Search Users

```graphql
{
  users(
    username: "", # exact username
    username_Icontains: "", # username contains
    email: "", # exact email
    email_Icontains: "", # email contains
    fullName: "", # exact fullName
    fullName_Icontains: "" # fullName contains
    isOnline: true
  ) {
    edges {
      node {
        id
        pk
        email
        username
        fullName
        image
        cover
	isOnline
      }
    }
  }
}
```