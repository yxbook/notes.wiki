# 生成
```java
JWT.create()
                .withIssuer("www.larunda.com.cn")
                .withSubject(iotSecurityBean.getId())
                .withJWTId(tokenId)
                .withIssuedAt(now)
                .withNotBefore(now)
                .withExpiresAt(expireTime)
                .withClaim("site", site)
                .withClaim("endpoint", endpoint)
                .withClaim("platform", platform)
                .withClaim("username", iotSecurityBean.getUsername())
                .withArrayClaim("roles", roles.toArray(new String[roles.size()]))
                .sign(algorithm);

```
# 解析

```java

 DecodedJWT jwt = JWT.decode(token);
            return jwt.getClaim("platform").asString();

```