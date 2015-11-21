### Overview

Secrets are, well, secret. Managing secrets are done via setting environment variables which are loaded into the application using the [Figaro](https://github.com/laserlemon/figaro) gem.

To set a variable in a POSIX environment:

```bash
set MY_SECRET='secret'
```

To set a variable using the Fish shell:

```bash
set -xg MY_SECRET 'secret'
```

For Windows you'll need to set your environment variable using a UI.

Here is a good guide for doing so: http://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10