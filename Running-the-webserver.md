**Note:** Only supported on Windows.

### Supported platforms:

- Visual Studio 2008 Development Server
- IIS 7.0 (Integrated Pipeline Mode)
- Cassini Web Server for VS 2008 (free)
- IronScheme WebServer

### Installation:

1. Create a virtual application & directory.
2. Create a 'bin' directory within this root directory.
3. Copy all the dll files from the IronScheme installation directory to the 'bin' directory. Or make symlinks with mklink.
4. Copy the 'ironscheme' directory from the IronScheme installation directory to the 'bin' directory. Or make symlinks with mklink.
5. Optionally copy the 'srfi' & 'lib' directories from the <br>IronScheme installation directory to the 'bin' directory, if needed. Or <br>make symlinks with mklink.
6. Copy the entire contents of the 'websample' directory from the <br>IronScheme installation directory to the root directory of the created <br>virtual directory.

### Test pages:

- test.ss
- test2.ss

### Samples:

- /blog - simple blog
- /doc - work in progress, documentation site
