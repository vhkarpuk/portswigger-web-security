# JWT authentication bypass via jku header injection

**Category:** JWT
**Level:** Practitioner
**Mechanism:** Untrusted `jku` URL → attacker-controlled JWK Set → forged administrator JWT

**Lab URL:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection

---

## Vulnerability

The application accepts a `jku` value from the JWT header and uses the URL to retrieve the key set used to validate the token signature. Because it does not restrict this URL to a trusted source, an attacker can host a public key they control, sign a modified JWT with its matching private key, and change the `sub` claim to `administrator`.

## Reconnaissance & Exploitation

I logged in as `wiener` and sent the authenticated `GET /my-account` request to Burp Repeater. I used the request as the starting point for testing the protected `/admin` path.

In Burp''s **JWT Editor Keys** tab, I created a new RSA key and generated the key pair. The key ID shown by Burp was:

```text
161d019c-3e76-4fdf-93e1-5d81fba2480e
```

I copied the **public key as JWK** and placed it inside a JWK Set in the exploit server''s **Body** field. I set the exploit file path to `/exploit` and stored the response. The JWK Set included the public RSA values and the matching `kid`:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "e": "AQAB",
      "kid": "161d019c-3e76-4fdf-93e1-5d81fba2480e",
      "n": "<public RSA modulus copied from Burp>"
    }
  ]
}
```

The JWK Set was available at:

```text
https://exploit-0a7500c704c84a1082a55ad70119004b.exploit-server.net/exploit
```

Back in the Repeater request for `GET /admin`, I opened the JWT Editor and changed the header to reference the published key. I set `kid` to the generated key ID and added `jku` with the exploit server URL. I changed the payload''s `sub` claim from `wiener` to `administrator`:

```json
{
  "kid": "161d019c-3e76-4fdf-93e1-5d81fba2480e",
  "alg": "RS256",
  "jku": "https://exploit-0a7500c704c84a1082a55ad70119004b.exploit-server.net/exploit"
}
```

```json
{
  "iss": "portswigger",
  "sub": "administrator"
}
```

I clicked **Sign**, selected the RSA key I had generated, kept **Don''t modify header** selected, and confirmed the signing operation. Burp signed the modified token with the private key; the corresponding public key was the one hosted in the JWK Set.

Because Repeater''s forged token did not automatically replace the cookie in the browser, I copied the serialized JWT and updated the `session` cookie in Chrome DevTools (**F12 > Application > Cookies**) for the lab domain. I then followed the redirect and requested `/admin`. The response displayed the administrator panel and listed the users, including Carlos.

From the admin response, I used the delete endpoint for Carlos:

```http
GET /admin/delete?username=carlos HTTP/2
Host: 0af4001304d94abb82245b60008700d6.web-security-academy.net
Cookie: session=<forged administrator JWT>
```

The application displayed **“User deleted successfully!”** and the lab banner changed to **“Congratulations, you solved the lab!”**

## Impact

An attacker can forge a valid session token for another user, including an administrator, and perform administrative actions such as deleting user accounts.

## Remediation

- Do not accept arbitrary key-set URLs from the JWT header. Retrieve signing keys only from a configured, trusted JWKS endpoint.
- Validate the token''s signature against trusted keys and enforce an explicit algorithm allowlist.
- Derive roles and permissions from trusted server-side state, and perform authorization checks for every administrative action.
- Reject unexpected JWT headers and claims, including untrusted `jku` values.

## References

- **OWASP:** A07:2021 Identification and Authentication Failures
- **CWE:** CWE-347 (Improper Verification of Cryptographic Signature)

## Notes

- The `jku` header value is the full URL of the stored JWK Set; in this lab it ends in `/exploit`.
- The JWK Set must contain the public key and matching `kid`. Keep private RSA parameters in Burp for signing; do not publish them in the JWK Set.
- Copying the serialized JWT into the browser''s `session` cookie was needed because changing the request in Repeater alone did not update the browser''s cookie.

