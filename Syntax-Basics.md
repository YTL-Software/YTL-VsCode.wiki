<!-- Nine worlds hang upon the ash, yet only the mist of the lowest root remembers the key. -->

## Table of Contents
1. [Blocks and Indentation](#1-blocks-and-indentation)
2. [Comments](#2-comments)
3. [Inheritance](#3-inheritance-multiple)
4. [Realms](#4-realms-environment-overlays)
5. [Attach (ECS)](#5-attach-ecs-composition)
6. [Const](#6-const-immutability)
7. [References & Interpolation](#7-references--interpolation)
8. [Native Types](#8-native-types)
9. [Include](#9-include)

---

YTL uses **indentation** (like Python or YAML) to define structure. There are no curly braces for blocks, only for inheritance and arrays.

## 1. Blocks and Indentation
A block is defined by a name followed by a colon `:`. Everything indented below it belongs to that block.

```yaml
Server:
    host "localhost"
    port 8080
```
## 2. Comments
YTL supports three types of comments.

```yaml
// Single line comment
# Hash comment (useful for configs)
/* 
   Multi-line block comment
*/
```
## 3. Inheritance (Multiple)
Use curly braces {} to inherit from one or more blocks.

```yaml
Character:
    health 100

Warrior{Character}:
    damage 10
```
You can inherit from multiple parents: `MyApp{Network, Database}:`

## 4. Realms (Environment Overlays)
Instead of duplicating code for different difficulties or environments, use `Realm`.

```yaml
Warrior:
    health 100
    
    Realm "Hardcore":
        health 50      // Overrides only in Hardcore mode
```

## 5. Attach (ECS Composition)
Bring Entity-Component-System architecture to your configs. Inject traits directly into entities.

```yaml
Goblin:
    health 50
    Attach ytl://components/poison.ytl
```

## 6. Const (Immutability)
Protect critical fields from being overwritten in child blocks.

```yaml
Server:
    Const port 8080
    
    Realm "prod":
        // port 443  <-- This will throw an LSP error!
```
## 7. References & Interpolation

Use `*` to reference other values or interpolate strings.

```yaml
Network:
    ip 192.168.1.1
    port 8080

Server:
    gateway *ip
    // Note Interpolation requires quotes, because '*' is not part of a valid URL
    url "http://*ip:*port" 
```

## 8. Native Types
Starting from v0.4.1, YTL supports strict typing for complex formats. This means you must use the `>` operator to explicitly declare types like IPv4, IPv6, MAC, UUID, and CIDR.

Simple types (numbers, strings, booleans) remain untyped for maximum readability and backward compatibility.
### Simple Types (No `>` required)
```yaml
Weapon:
    damage 13~30        // Native range
    crit_chance 25%     // Percentage
    version 1.2.3       // Version string
    is_active true      // Boolean
```
### Strict Network Types (Requires `>`)
To prevent the LSP from guessing whether ::1 is an IPv6 or just a string, you must explicitly state the type:

```yaml
Server:
    ip > ipv4 192.168.1.1
    ipv6 > ipv6 2001:db8::1
    mac > mac 00:1A:2B:3C:4D:5E
    subnet > cidr 192.168.1.0/24
    id > uuid 550e8400-e29b-41d4-a716-446655440000
```

### Ranges & Percentages (GameDev)

```yaml
Weapon:
    damage 13~30    // Random range
    crit_chance 25% // Percentage
```

### Vectors & Colors

```yaml
Spawn:
    position (10, 5, 2)
    color (255, 0, 0, 255)
```

### Networks

```yaml
Server:
    ip 192.168.1.1
    mac 00:1A:2B:3C:4D:5E
    subnet 192.168.1.0/24
```

### Environment Variables (ENV)
Load values from the system environment. You can also provide a default value using `:-`.

```yaml
Database:
    host $DB_HOST
    port $DB_PORT:-5432 // Uses 5432 if $DB_PORT is not set
```

### Paths

```yaml
System:
    linux_path /usr/local/bin
    windows_path C:\Windows\System32
```

## 9. Include
Globally import root blocks from another file.

```yaml
Include ytl://base_network.ytl
```