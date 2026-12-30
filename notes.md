## File Handling in Python

```python
# Writing
with open('output.txt', 'w') as f:
    f.write('Hello, file!\n')
    f.write('Second line\n')

# Reading
with open('output.txt', 'r') as f:
    content = f.read()
    print(content)

# Reading line by line
with open('output.txt', 'r') as f:
    for line in f:
        print(line.strip())
```

Always use `with` statements — they handle closing automatically.

## Python Dictionary Practice

```python
# Word frequency counter
text = 'the cat sat on the mat the cat'
freq = {}
for word in text.split():
    freq[word] = freq.get(word, 0) + 1
print(freq)  # {'the': 3, 'cat': 2, 'sat': 1, 'on': 1, 'mat': 1}

# Using collections.Counter
from collections import Counter
print(Counter(text.split()))
```

## Binary Search

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

sorted_arr = [1, 3, 5, 7, 9, 11]
print(binary_search(sorted_arr, 7))  # 3
```

Requires sorted input. Time complexity: O(log n).

## Bolt.new — Full-Stack App Generator

Browser-based AI that generates and deploys full-stack apps.

### Strengths
- Generates complete projects (frontend + backend)
- Deploys instantly
- Uses WebContainers (runs Node.js in browser)
- Great for prototyping

### Limitations
- Can struggle with complex requirements
- Limited backend options
- Code quality varies

## Git Rebase

Rebase replays your commits on top of another branch.

```bash
git checkout feature
git rebase main
```

### Merge vs Rebase
| Merge                  | Rebase                  |
|------------------------|-------------------------|
| Creates merge commit   | Linear history          |
| Preserves history      | Rewrites commit hashes  |
| Safe for shared branch | Only for local branches |

**Golden rule:** Never rebase commits that have been pushed to a shared branch.

## UDP — User Datagram Protocol

- **Connectionless** — no handshake
- **Unreliable** — no delivery guarantee
- **Fast** — minimal overhead

### Use cases
- Video streaming
- Online gaming
- DNS queries
- VoIP

### TCP vs UDP
| Feature      | TCP          | UDP          |
|-------------|-------------|-------------|
| Connection   | Yes          | No           |
| Reliability  | Guaranteed   | Best effort  |
| Speed        | Slower       | Faster       |
| Ordering     | Yes          | No           |

## REST API Principles

1. **Client-Server** separation
2. **Stateless** — each request carries all needed info
3. **Uniform Interface** — standard HTTP methods
4. **Resource-based** — URIs identify resources

### Example endpoints
```
GET    /api/users          # List users
GET    /api/users/42       # Get user 42
POST   /api/users          # Create user
PUT    /api/users/42       # Replace user 42
DELETE /api/users/42       # Delete user 42
```

Always use nouns for resources, not verbs.

## Linear Search

```python
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1

nums = [4, 2, 7, 1, 9]
print(linear_search(nums, 7))  # 2
print(linear_search(nums, 5))  # -1
```

Time complexity: O(n). Works on unsorted arrays.

## OpenCommit — AI Commit Messages

Generates meaningful commit messages from your staged changes.

### Setup
```bash
npm install -g opencommit
oco config set OCO_API_KEY=<key>
```

### Usage
```bash
git add .
oco  # generates commit message from diff
```

Follows conventional commit format. Saves time on writing descriptive messages.


<!-- fixed typo -->


<!-- indent fix -->

## Inheritance Example

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return f'{self.name} says Woof!'

class Cat(Animal):
    def speak(self):
        return f'{self.name} says Meow!'

for a in [Dog('Rex'), Cat('Whiskers')]:
    print(a.speak())
```

## Docker Volumes

Volumes persist data beyond container lifecycle.

```bash
# Named volume
docker volume create mydata
docker run -v mydata:/app/data nginx

# Bind mount (host directory)
docker run -v $(pwd)/data:/app/data nginx

# List volumes
docker volume ls

# Inspect
docker volume inspect mydata
```

Prefer named volumes over bind mounts in production.

## String Manipulation Basics

```python
s = 'hello world'

print(s.upper())         # HELLO WORLD
print(s.title())         # Hello World
print(s.split())         # ['hello', 'world']
print(s.replace('o', '0'))  # hell0 w0rld
print(s.count('l'))      # 3
print(s.find('world'))   # 6
```

String methods return new strings — strings are immutable in Python.

## Armstrong Number

An Armstrong number is a number that equals the sum of its digits each raised to the power of the number of digits.

```python
def is_armstrong(n):
    digits = str(n)
    power = len(digits)
    return n == sum(int(d) ** power for d in digits)

# Examples: 153 = 1^3 + 5^3 + 3^3
print(is_armstrong(153))  # True
print(is_armstrong(370))  # True
```

## HTTPS & TLS

HTTPS = HTTP + TLS encryption.

### TLS handshake (simplified)
1. Client Hello (supported cipher suites)
2. Server Hello (chosen cipher + certificate)
3. Key exchange (asymmetric → symmetric key)
4. Encrypted communication begins

### Why HTTPS matters
- Encrypts data in transit
- Authenticates the server via certificates
- Prevents man-in-the-middle attacks
- Required for modern web features (service workers, geolocation)

## Caching Strategies

### Where to cache
- Browser cache (Cache-Control headers)
- CDN (edge caching)
- Application cache (Redis, Memcached)
- Database query cache

### Cache invalidation strategies
- **TTL** — expire after time
- **Write-through** — update cache on write
- **Write-behind** — async cache update
- **Cache-aside** — app manages cache explicitly

> "There are only two hard things in CS: cache invalidation and naming things."


<!-- indent fix -->


<!-- indent fix -->

## Binary Search

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

sorted_arr = [1, 3, 5, 7, 9, 11]
print(binary_search(sorted_arr, 7))  # 3
```

Requires sorted input. Time complexity: O(log n).

## Load Balancers

Distribute incoming traffic across multiple servers.

### Algorithms
- **Round Robin** — rotate through servers
- **Least Connections** — send to least busy
- **IP Hash** — consistent routing by client IP
- **Weighted** — proportional to server capacity

### Layer 4 vs Layer 7
- L4: routes based on IP/port (faster)
- L7: routes based on HTTP content (smarter)

Tools: Nginx, HAProxy, AWS ALB/NLB

## Factorial

```python
# Iterative
def factorial_iter(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

# Recursive
def factorial_rec(n):
    return 1 if n <= 1 else n * factorial_rec(n - 1)

print(factorial_iter(5))  # 120
```

## Nested Loop — Multiplication Table

```python
for i in range(1, 6):
    for j in range(1, 11):
        print(f'{i} x {j} = {i*j}')
    print('---')
```

Useful for practising nested iteration and formatting.

## File Handling in Python

```python
# Writing
with open('output.txt', 'w') as f:
    f.write('Hello, file!\n')
    f.write('Second line\n')

# Reading
with open('output.txt', 'r') as f:
    content = f.read()
    print(content)

# Reading line by line
with open('output.txt', 'r') as f:
    for line in f:
        print(line.strip())
```

Always use `with` statements — they handle closing automatically.

## Nested Loop — Multiplication Table

```python
for i in range(1, 6):
    for j in range(1, 11):
        print(f'{i} x {j} = {i*j}')
    print('---')
```

Useful for practising nested iteration and formatting.

## DNS Resolution

DNS translates domain names to IP addresses.

### Resolution flow
1. Browser cache → OS cache → Router cache
2. Recursive resolver (ISP)
3. Root nameserver → TLD nameserver → Authoritative nameserver

### Common record types
| Type  | Purpose              | Example            |
|-------|----------------------|--------------------|
| A     | IPv4 address         | 93.184.216.34      |
| AAAA  | IPv6 address         | 2606:2800:220:1::  |
| CNAME | Alias                | www → example.com  |
| MX    | Mail server          | mail.example.com   |
| TXT   | Verification/SPF     | v=spf1 ...         |

```bash
nslookup example.com
dig example.com A
```

## Reverse Proxy

Sits in front of backend servers and forwards client requests.

### Benefits
- SSL termination
- Load balancing
- Caching static content
- Hiding backend topology
- Rate limiting

### Nginx reverse proxy config
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
    }
}
```


<!-- updated examples -->

## Cursor — AI-First Code Editor

Fork of VS Code with deep AI integration.

### Standout features
- Tab completion that understands context
- Cmd+K for inline edits
- Chat with codebase awareness
- Multi-file editing in one prompt

### Tips
- Use `.cursorrules` to set project conventions
- Reference files with `@filename` in chat
- Composer mode for multi-file changes

## OSI Model — 7 Layers

| Layer | Name         | Protocol Examples    |
|-------|-------------|---------------------|
| 7     | Application  | HTTP, FTP, SMTP     |
| 6     | Presentation | SSL/TLS, JPEG       |
| 5     | Session      | NetBIOS, RPC        |
| 4     | Transport    | TCP, UDP            |
| 3     | Network      | IP, ICMP            |
| 2     | Data Link    | Ethernet, WiFi      |
| 1     | Physical     | Cables, Signals     |

**Mnemonic:** Please Do Not Throw Sausage Pizza Away (bottom-up)


<!-- formatting -->


<!-- updated examples -->

## REST API Principles

1. **Client-Server** separation
2. **Stateless** — each request carries all needed info
3. **Uniform Interface** — standard HTTP methods
4. **Resource-based** — URIs identify resources

### Example endpoints
```
GET    /api/users          # List users
GET    /api/users/42       # Get user 42
POST   /api/users          # Create user
PUT    /api/users/42       # Replace user 42
DELETE /api/users/42       # Delete user 42
```

Always use nouns for resources, not verbs.

## Subnetting Basics

### CIDR notation
- `192.168.1.0/24` → 256 addresses, 254 usable hosts
- `10.0.0.0/8` → Class A, ~16 million hosts

### Quick subnet math
| CIDR | Subnet Mask     | Hosts |
|------|-----------------|-------|
| /24  | 255.255.255.0   | 254   |
| /25  | 255.255.255.128 | 126   |
| /26  | 255.255.255.192 | 62    |
| /27  | 255.255.255.224 | 30    |
| /28  | 255.255.255.240 | 14    |

Usable hosts = 2^(32 - prefix) - 2

## Bolt.new — Full-Stack App Generator

Browser-based AI that generates and deploys full-stack apps.

### Strengths
- Generates complete projects (frontend + backend)
- Deploys instantly
- Uses WebContainers (runs Node.js in browser)
- Great for prototyping

### Limitations
- Can struggle with complex requirements
- Limited backend options
- Code quality varies

## TCP Three-Way Handshake

1. **SYN** — Client sends SYN with initial sequence number
2. **SYN-ACK** — Server responds with its own SYN + ACK
3. **ACK** — Client acknowledges, connection established

### Why three steps?
Both sides must agree on initial sequence numbers to guarantee reliable, ordered delivery.

### Connection teardown (4-way)
FIN → ACK → FIN → ACK

TCP is **connection-oriented** and **reliable** — it retransmits lost segments.

## Nested Loop — Multiplication Table

```python
for i in range(1, 6):
    for j in range(1, 11):
        print(f'{i} x {j} = {i*j}')
    print('---')
```

Useful for practising nested iteration and formatting.

## File Handling in Python

```python
# Writing
with open('output.txt', 'w') as f:
    f.write('Hello, file!\n')
    f.write('Second line\n')

# Reading
with open('output.txt', 'r') as f:
    content = f.read()
    print(content)

# Reading line by line
with open('output.txt', 'r') as f:
    for line in f:
        print(line.strip())
```

Always use `with` statements — they handle closing automatically.


<!-- updated examples -->

## Inheritance Example

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return f'{self.name} says Woof!'

class Cat(Animal):
    def speak(self):
        return f'{self.name} says Meow!'

for a in [Dog('Rex'), Cat('Whiskers')]:
    print(a.speak())
```

## Claude Code — Observations

Anthropic's CLI coding agent.

### Strengths
- Excellent at multi-file refactoring
- Understands project context across many files
- Strong at writing tests
- Good at explaining existing code

### Setup
```bash
npm install -g @anthropic-ai/claude-code
claude
```

Works directly in the terminal. Reads your repo and makes edits in place.

## Windsurf — Codeium's IDE

### Features
- Cascade: agentic workflow that reads, plans, and edits
- Flows: tracks your intent across multiple steps
- Fast autocomplete
- Free tier available

### Compared to Cursor
- Cascade is more autonomous than Cursor's Composer
- Windsurf feels more guided, Cursor more manual
- Both are VS Code forks

## String Manipulation Basics

```python
s = 'hello world'

print(s.upper())         # HELLO WORLD
print(s.title())         # Hello World
print(s.split())         # ['hello', 'world']
print(s.replace('o', '0'))  # hell0 w0rld
print(s.count('l'))      # 3
print(s.find('world'))   # 6
```

String methods return new strings — strings are immutable in Python.

## Subnetting Basics

### CIDR notation
- `192.168.1.0/24` → 256 addresses, 254 usable hosts
- `10.0.0.0/8` → Class A, ~16 million hosts

### Quick subnet math
| CIDR | Subnet Mask     | Hosts |
|------|-----------------|-------|
| /24  | 255.255.255.0   | 254   |
| /25  | 255.255.255.128 | 126   |
| /26  | 255.255.255.192 | 62    |
| /27  | 255.255.255.224 | 30    |
| /28  | 255.255.255.240 | 14    |

Usable hosts = 2^(32 - prefix) - 2


<!-- snippet correction -->


<!-- updated examples -->
