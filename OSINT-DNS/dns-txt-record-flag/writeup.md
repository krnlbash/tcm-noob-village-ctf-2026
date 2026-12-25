# Flag Hidden in a DNS TXT Record

**Category:** OSINT / DNS Reconnaissance
**Difficulty:** Easy
**Target:** `knock.knock.ecyber.org`

## Challenge Description

A hint indicated that DNS records can store more than service mappings, including verification data and administrative notes, and asked for investigation of a specific hostname's DNS records.

## Methodology

1. Queried the TXT record for the target hostname:
   ```bash
   dig TXT knock.knock.ecyber.org
   ```
2. Response contained a single TXT record:
   ```
   knock.knock.ecyber.org. 5  IN  TXT  "Tk9PQntub19wdW5jaGxpbmVfaGVyZX0="
   ```
3. Recognized the value as Base64 (character set, `=` padding) and decoded it directly:
   ```bash
   echo "Tk9PQntub19wdW5jaGxpbmVfaGVyZX0=" | base64 -d
   ```

## Tools Used

- `dig` (DNS TXT record query)
- `base64` (decoding)

## Lessons Learned

- TXT records can hold any text. They're normally used for things like SPF, DKIM, DMARC and domain verification, so they're worth checking.
- Some training zones only resolve through a specific resolver, so run the query from a machine that uses it.

## Flag

```
NOOB{no_punchline_here}
```
