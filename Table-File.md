The table file is UniNAT's main configuration file and specifies the mapping between IPv4 subnets. Also if the file format seems to be pretty easy and understandable, there are some pitfalls that you need to avoid, otherwise you may encounter unexpected results.

# General structure

The following excerpt is valid content of a table file:

```
10.0.0.0/8      192.168.255.0/24
172.16.0.0/12   192.168.255.0/24
192.168.0.0/16  192.168.255.0/24
```

As you can see, each line contains a pair of IPv4 addresses with a CIDR-suffix. The type of spacing between the two addresses may be a space (ASCII: 0x20) or a tabulator character (ASCII: 0x09). It is acceptable to end a line either with a single line feed (ASCII: 0x0A) or with a combination of carriage return (ASCII: 0x0D) and line feed (ASCII: 0x0A) (in this order).

A table file will become invalid (and may be interpreted in a wrong way), if you differ from this form. Also, at the moment, there is no way of including comments in a table file.

# Interpretation

UniNAT will interpret each line as a table entry. The first component of the table entry represents the *original address*, while the second one is the *replacement address*.

# Rules

 * It is mandatory that none of the IPv4 *original address* ranges overlap, otherwise the table file becomes invalid.
 * If possible, you should avoid fragmentation of ranges. The longer your table file gets the higher your network latency will be.