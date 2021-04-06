```ruby
def self.build
  # use #{CREW_MESON_LTO_OPTIONS} variable to make sure everything ends up in the correct place.
  system "meson #{CREW_MESON_LTO_OPTIONS} builddir"

  # show the options are during compile, which can be useful for debugging
  system 'meson configure builddir'

  # compile source code into executable binaries
  system 'ninja -C builddir'
end

def self.install
  system "DESTDIR=#{CREW_DEST_DIR} ninja -C builddir install" # install the built binaries into your system
end
```