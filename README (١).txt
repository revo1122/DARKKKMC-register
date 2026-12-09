DarkMc-Register 1.0.0 - Paper plugin source project

Target: Paper 1.21.11, Java 21
Build: GitHub Actions workflow included, or run: mvn clean package (requires JDK 21 and Maven)
Output: target/DarkMc-Register-1.0.0.jar

Commands:
  /register <password> <confirm>
  /login <password>
  /changepassword <old> <new>
  /darkmcregister help
  /darkmcregister reload
  /darkmcregister info
  /darkmcregister unregister <player>
  /darkmcregister setpassword <player> <password>

Permissions:
  darkmcregister.admin  (default OP)
  darkmcregister.bypass (default false)

Important authentication behavior:
- With server.properties online-mode=true, Minecraft itself authenticates every joining player. DarkMc-Register therefore lets them in without a second password. Cracked clients cannot join in this mode.
- With online-mode=false, all players must register/login. A plugin cannot safely identify a premium account merely from its username or UUID in offline mode. For mixed premium/cracked automatic login, install and configure a trusted authentication bridge such as FastLogin and add an explicit integration; this standalone build does not pretend to verify premium users.

Security notes:
- Passwords are stored as PBKDF2-HMAC-SHA256 hashes with random salts, never as plaintext.
- Use strong passwords and keep accounts.yml private.
- Do not grant darkmcregister.bypass to ordinary players.
- Test on a backup server before production.
