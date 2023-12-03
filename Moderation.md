***

# Ban
Bans the given member from the server, removing 7 days of their messages.

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `Ban` | `<user> {reason}` | Bans the user with the given reason |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.ban @Dark-LYNN Breaking Tos` | Bans the user Dark-LYNN with reason "Breaking Tos"  |
| `a.ban @Dark-LYNN` | Bans the user Dark-LYNN without reason |

***

# Clean
Quickly delete multiple messages from a channel.

<p style="color:indianred;font-weight:700;">Note: <code style="font-size:small;color:lightblue;">Akira can only delete messages up to 14 days old, as per Discord's Terms of Service.</code></p>

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `clean` | `<Filter> {channel}` | Clears multiple messages using filters |

<p>Filters may be used to only clear messages that meet the specified criteria</p>

### **Filters:**
| Filter | Description |
| ------- | ----------- |
| `user <member>` | Deletes messages sent by the mentioned member. |
| `bots` | Deletes messages sent by bots. |
| `akira` | Deletes messages sent by akira. |
| `me` | Deletes messages sent by you. |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.clean user @Dark-LYNN` | Clears all messages from @Dark-LYNN |
| `a.clear akira #general` | Clears all messages in #general from Akira |