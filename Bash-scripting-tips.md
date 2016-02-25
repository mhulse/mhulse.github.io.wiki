### Semi colons `;`
Semi colons are use when EOL is missing; if EOL exists, no semi colon is required.

### Assignment

When assigning, no spaces around the `=`.

```bash
foo='baz'
echo $foo
```

### Conditionals

When comparing, put spaces before and after the `=`.

```bash
foo='baz';
if [ $foo = 'baz' ]
    then
        echo $foo
fi
```