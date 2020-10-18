API blocks:

## session
```
{
   handle: string,
   userId: string,
   userDataInJWT: {...}
}
```

## cookieInfo
```
{
   token: string,
   expiry: number,
   createdTime: number,
   cookiePath: string,
   cookieSecure: boolean,
   sameSite: "none" | "lax" | "strict"
   domain?: string,
}
```

## user
```
{
   id: string,
   email: string
}
```