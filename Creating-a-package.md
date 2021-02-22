## Creating a package installed from source

1. Create an empty file in `/usr/local/lib/crew/packages` with a `.rb` extension. If you want to add a recipe for a package called bc, name the file `bc.rb`.

2. Update the content of the file to conform with the following template:
```ruby
require 'package'

class Bc < Package                 # The first character of the class name must be upper case
  description 'bc is an arbitrary precision numeric processing language.'
  homepage 'http://www.gnu.org/software/bc/'
  version '1.07.1'
  compatibility 'all'
  source_url 'https://ftp.gnu.org/gnu/bc/bc-1.07.1.tar.gz'
  source_sha256 '62adfca89b0a1c0164c2cdca59ca210c1d44c3ffc46daf9931cf4942664cb02a'   # Use the command "sha256sum"

  depends_on 'readline'            # packages required by this package
  depends_on 'flex' => :build      # packages with "=> :build" are only required if you're building from source 
  depends_on 'ed' => :build

  def self.build                   # the steps required to build the package
    system "./configure \
            #{CREW_OPTIONS} \
            --with-readline"
    system "make"
  end

  def self.install                 # the steps required to install the package
    system "make", "DESTDIR=#{CREW_DEST_DIR}", "install"
  end

  def self.check                   # the steps required to check if the package was built ok
    system "make", "check"
  end
end
```
3. Use "--prefix=#{CREW_PREFIX}" on configure and "DESTDIR=#{CREW_DEST_DIR}" on install to make sure everything ends up in the correct place.

4. Try your recipe via `crew install pkgname`, e.g. `crew install bc`.

5. Ensure your package was successfully installed.  To confirm, execute `crew files pkgname` and make sure there are files listed and they appear to be in the correct location.

6. Ensure your package can be uninstalled without leaving file residue behind.  To confirm, execute `crew remove pkgname` and make sure there are no files remaining from the `crew files pkgname` command output.

7. Copy your package from `/usr/local/lib/crew/packages/pkgname.rb` to the repository `/path/to/repo/chromebrew/packages` directory.

8. Commit your changes and create a pull request.  The commit message should be `Add pkgname package`.  Please add a short description in the PR to explain the new package and any helpful links for more information.

## Testing a pre-compiled binary

To test a pre-compiled binary file of your new package or to an existing one, you must first create a source-only package like above if it does not exist. After that:

1. Use `crew build pkgname`, e.g. `crew build bc`. 

2. If you see `<pkgname>-<version>-chromeos-<arch>.tar.xz is built!`, it means everything worked fine and the compressed file has everything you need. It will also create a .sha256 file that has the sha256 of the .tar.xz file.

3. Test your new binary.  Add the following in your pkgname.rb file right below the `source_url` and `source_sha256` lines:
```ruby
  binary_url ({
    <arch>: 'file:///path/to/your/pre-compiled/binary/<pkgname>-<version>-chromeos-<arch>.tar.xz'
  })
  binary_sha256 ({
    <arch>: '<sha256 hash here>'
  })
```
4. Make sure to add to the correct architecture. It could be i686, armv7l or aarch64 (the name will be included in the .tar.xz filename). There may be more than one type of pre-compiled binary; each for a different architecture.

5. Copy pkgname.rb to `/usr/local/lib/crew/packages` and then attempt to install.
```bash
$ cp pkgname.rb /usr/local/lib/crew/packages
$ crew install pkgname
```
6. Test the installation:
```bash
$ crew files pkgname
$ pkgcmd --version
$ pkgcmd --help
$ pkgcmd ...
```
Replace pkgcmd with any binary executable(s) installed from the package, if applicable.

7. Remove the `binary_url` and `binary_sha256` lines from pkgname.rb if the binary test is successful.

8. Create a pull request to submit the changes.

PS. Some useful template for source code build:
1) Building package from source code using `cmake`
```ruby
  def self.build
    system "mkdir -p build"
    Dir.chdir("build") do
      system "cmake",
             "-DCMAKE_INSTALL_PREFIX:PATH=#{CREW_PREFIX}",
             "-DCMAKE_LIBRARY_PATH=#{CREW_LIB_PREFIX}",
             ".."
      system "make"
    end
  end

  def self.install                 # the steps required to install the package
    Dir.chdir("build") do
      system "make", "DESTDIR=#{CREW_DEST_DIR}", "install"
    end
  end
```