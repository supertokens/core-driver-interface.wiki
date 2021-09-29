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
   createdTime: number
}
```

## EmailPassword user
```
{
   id: string,
   email: string,
   timeJoined: number // this is only in CDI >= 2.5
}
```

## ThirdParty user
```
{
   id: string,
   timeJoined: number,
   email: string,
   thirdParty: {
      id: string,
      userId: string
   }
}
```

## ThirdPartyEmailPassword user
```
{
   id: string,
   timeJoined: number,
   email: string,
   thirdParty?: {
      id: string,
      userId: string
   }
}
```