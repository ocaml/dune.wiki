# Notes

Attendees: Chukwuma Akunyili, @rgrinberg, @Alizter, @shonfeder, @Leonidas-from-XIV, @mefyl

## Sandboxing

- Everything should be sandboxed
- The copy sandbox mode is slow but it allows mutation of the contents
- Landlock works well on Linux, macOS has a similar functionality, Windows does not have a good alternative

## Copy rules replacement

- Scheduled but hasn't happened yet
- The speedup observed is due to the digest speed because they don't need to be digested anymore

## 3.25 release (@shonfeder)

- One more regression due to a copy file change
- Only mirage-fest affected
- Shon will cut the final release