# sharedb-ace-backend

Documentation: <https://docs.sourceacademy.org>.

The backend for the collaborative editor in the [Source Academy](https://github.com/source-academy/frontend).

Based on the original version by [She Jiayu](https://github.com/jiayushe/sharedb-ace-backend) and [Jethro Kuan](https://github.com/jethrokuan/sauce).

## Running locally

Needs Node 24 (the version in `.node-version`; see the [Node.js version](https://docs.sourceacademy.org/developer/node-version) page).

```
$ git clone https://github.com/source-academy/sharedb-ace-backend.git
$ yarn install
$ node index.js
```

Then set in your frontend environment:

```
REACT_APP_SHAREDB_BACKEND_URL=http://localhost:8080/
```
