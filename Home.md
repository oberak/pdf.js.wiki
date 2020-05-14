# Forked from [PDJ.js](https://github.com/mozilla/pdf.js)

## Requirements
  - [Node.js](http://nodejs.org)
  - [Git client](https://github.com/git-for-windows/git/releases)
  - [GitHub Account](https://github.com/)


## Setting up
  - for Windows
```
git config --global core.autocrlf input
```

## Development

### Fork:
  * Sign in to [GitHub](https://github.com/)
  * Go to [mozilla/pdf.js](https://github.com/mozilla/pdf.js)
  * Click the **[Fork]** button up top

### Clone:
```
git clone git://github.com/oberak/pdf.js.git
cd pdf.js
```

### Pull additional libraries and tools:
```
git submodule init
git submodule update
npm install
```

### Add upstream repository:
```
git remote add upstream git://github.com/mozilla/pdf.js.git
```

### Periodically fetch:
```
git fetch upstream
```

## References
  - [mozilla/pdf.js](https://github.com/mozilla/pdf.js)
  - [pdf.js Contributing](https://github.com/mozilla/pdf.js/wiki/Contributing)