Hey there, so you want to be an admin for your group on Holodex? great! :smile: 

_This guide is a work in progress, things will change as the app improves. If something is confusing, please [let us know](https://github.com/open-app/holodex/issues) and we'll help you out._

## Managing your group's data (old .yml way)

Holodex data is currently stored in flat directories of YAML files.

To get started, you first need a GitHub repo to store your data. As an example, check out [holodex/enspiral-data](https://github.com/holodex/enspiral-data).

Next, you need to make directories for each of the various types of data, namely 'groups', 'people', 'relationshipTypes' and 'roleTypes'.

Now, we need to enter our data as YAML files within one of these directories based on the type of data. The name of the file (including the type directory name and minus the '.yml' extension) will be the '@id' of the object, which you can reference in other objects. Here's what each type of data looks like:

### RoleType

```yml
'@type': RoleType
id: roleTypes/desk-collector
name: Desk Collector
pluralName: Desk Collectors
label: "{desk-collector} is a Desk Collector."
```

### RelationshipType

```yml
'@type': RelationshipType
name: membership
pluralName: memberships
description: A member is part of a group
roleTypes:
  - '@type': RoleType
    id: roleTypes/member
    name: member
    pluralName: members
    relationshipType: relationshipTypes/membership
    label: "{member} is a member of {group}"
  - '@type': RoleType
    id: roleTypes/group
    name: group
    pluralName: groups
    relationshipType: relationshipTypes/membership
    label: "{group} has member {member}"
```

### Person

```yml
'@type': Person
name: Mikey
image: http://gravatar.com/avatar/22ee24b84d0a2a9446fc9c0fe0652c46?s=512&d=identicon
relationships:
  - '@type': Relationship
    type: relationshipTypes/membership
    roles:
      - '@type': Role
        type: roleTypes/member
        agent: people/mikey
      - '@type': Role
        type: roleTypes/group
        agent: groups/enspiral-craftworks
  - '@type': Relationship
    type: relationshipTypes/mentorship
    roles:
      - '@type': Role
        type: roleTypes/mentee
        agent: people/mikey
      - '@type': Role
        type: roleTypes/mentor
        agent: people/simon
```

### Group

```yml
'@type': Group
name: Enspiral Craftworks
image: http://i.imgur.com/ErXtiQw.png
relationships:
  - '@type': Relationship
    type: relationshipTypes/set
    roles:
      - '@type': Role
        type: roleTypes/subgroup
        agent: groups/enspiral-craftworks
      - '@type': Role
        type: roleTypes/parent-group
        agent: groups/enspiral-services
```

## Maintaining your group instance (dream)

A holodex instance is a git repo of:

- `.csv` files in 'data' dir
  - [ ] people
  - [ ] groups
  - [ ] roleTypes
  - [ ] roles
  - [ ] relationshipTypes
  - [ ] relationships
  - [ ] linkTypes
- `.js` files in 'config' dir
- holodex installed as a 'start' script in `package.json`
- dokku installed as a 'deploy' script in `package.json`

