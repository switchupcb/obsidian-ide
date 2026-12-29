filters:
  or:
    - file.inFolder("[[id/pointer]]")
    - file.inFolder("[[id/data]]")
    - file.inFolder("[[id/id]]")

formulas:
  sort_ulid: if(file.name.split("__")[0].length >= 26, (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[0]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[0])[0].length, 0) * 35184372088832) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[1]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[1])[0].length, 0) * 1099511627776) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[2]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[2])[0].length, 0) * 34359738368) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[3]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[3])[0].length, 0) * 1073741824) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[4]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[4])[0].length, 0) * 33554432) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[5]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[5])[0].length, 0) * 1048576) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[6]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[6])[0].length, 0) * 32768) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[7]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[7])[0].length, 0) * 1024) + (if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[8]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[8])[0].length, 0) * 32) + if("0123456789abcdefghjkmnpqrstvwxyz".contains(file.name.split("__")[0].slice(0, 10).lower().split("")[9]), "0123456789abcdefghjkmnpqrstvwxyz".split(file.name.split("__")[0].slice(0, 10).lower().split("")[9])[0].length, 0), 0)
  used_ids: file.links.filter(value.asFile().inFolder("[[id/id]]"))
  used_by: file.backlinks

properties:
  file.name:
    displayName: File
  note.q:
    displayName: Description
  note.files:
    displayName: Data Source
  note.path-sync-templater:
    displayName: Output Path
  formula.used_ids:
    displayName: Used IDs
  formula.used_by:
    displayName: Used By

views:
  - type: table
    name: Pointers (Map)
    filters:
      and:
        - file.inFolder("[[id/pointer]]")
    order:
      - note.q
      - file.name
      - note.files
      - formula.used_ids
      - note.path-sync-templater
    sort:
      - property: formula.sort_ulid
        direction: DESC

  - type: table
    name: Data (Code)
    filters:
      and:
        - file.inFolder("[[id/data]]")
    order:
      - file.name
      - formula.used_ids
      - formula.used_by
      - file.mtime
    sort:
      - property: formula.sort_ulid
        direction: DESC

  - type: table
    name: IDs (Words)
    filters:
      and:
        - file.inFolder("[[id/id]]")
    order:
      - file.name
      - formula.used_by
    sort:
      - property: file.name
        direction: ASC
