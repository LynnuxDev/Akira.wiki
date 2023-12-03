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

***

# Giverole
Quickly assign a role to a member.

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `giverole` | `<user> <role> {reason}` | Gives a user the mentioned role |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.giverole @Dark-LYNN @owner` | Gives @Dark-LYNN the @owner role |
| `a.giverole Everyone @member` | Gives the @member role to everyone in the server. |

***

# Kick
Kicks the given member from the server.

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `kick` | `<user> {reason}` | Kicks the given member from the server. |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.kick @Dark-LYNN Being annoying` | Kicks the user Dark-LYNN with reason "being annoying". |
| `a.kick @Dark-LYNN` | Kicks the user Dark-LYNN without reason. |

***

# Nick
Changes Akira's nickname in the server.

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `nick` | `<New Name>` | Changes Akira's Nickname. |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.nick That One Bot` | Changes Akira's nickname to "The One Bot". |
| `a.nick reset` | Resets Akira's nickname to "Akira". |

***

# Nuke
Clears all messages from a channel.

### **Usage:**
| Command | Options | Description |
| ------- | ------- | ----------- |
| `nuke` | `<channel> {reason}` | Clears all messages from a channel. |

### **Example:**
| Command | Description |
| ------- | ----------- |
| `a.nuke #general` | Clears all messages from #general. |
| `a.nuke #general spam` | Clears all messages from #general with reason "spam". |

***