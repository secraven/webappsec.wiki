My collection of tool documentation.

# Hydra
## Basic Options
-L = User list <br>
-P = Password list <br>
-t = Number of parallel connections <br>
-o = File to write output <br>
-v = Verbose output <br>

## Supported Services:

### 
**HTTP[s]**

**http-get-form** <br>
hydra somehost.com http-get-form "/target/site:_username_=^USER^&_password_=^PASS^:_Failed Login Message_" -L users.txt -P passwords.txt -t 20 -o results.txt <br><br>
**http-post-form** <br>
