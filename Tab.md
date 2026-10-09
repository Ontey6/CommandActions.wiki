# What does tab mean?
In this instance, tab is the tab completion at argument 0, which I will refer to as the `tab completion`.

You can see it by going into chat, typing `/`, and if nothing shows up, also pressing `TAB`.

# What does it do?
Tab modifies the tab completion of players in different circumstances.

# Turn it on
To use the tab features, you have to enable the listener in the config:

```yaml
listeners:
  tab: true # here
```

# Groups
Tab is group-based, so you can have multiple configurations.

start by creating you own group in the groups section:

```yaml
groups:
  my-group:
```

You now have an empty group.

# Name
Optional. if you don't set it, the group's section name is used.

The advantage is just that you can name the section whatever you want.

```yaml
my first group:
  name: 'my-group'
```

# List
A list, which does something different based on the type.

```yaml
my-group:
  list: [pl, plugins]
```

# Type
Values: `blacklist`, `whitelist`

Blacklist removes the list from the tab completion.

Whitelist sets the tab completion to reflect the list.

```yaml
my-group:
  type: blacklist
  list: [pl, plugins]
```

# Remove Namespaced
Removes all commands that have a namespace.

all commands have a namespace which looks like this:

`namespace`:`command`

```yaml
debloated:
  remove-namespaced: true
```

# Removed Namespaces
A list of the namespaces you want removed

```yaml
my-group:
  removed-namespaces:
    - minecraft
    - luckperms
```

# Permission
Varies in use, depending on `default`

```yaml
my-group:
  permission: tab.my-group
```

# Default
Handles how the permission is used.

true: The group is used by every player and the permission is a bypass.

false: The group only applies to players with the permission.