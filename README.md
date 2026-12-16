# aaronma1.github.io

Source for Aaron Ma's website: <https://aaronma1.github.io>.

The page is `index.md`. GitHub Pages builds it with Jekyll and the minima theme. Styles are in `assets/css/style.scss`.

## Replace the CV

1. Save the new CV as `assets/cv.pdf`. Keep that exact name.
2. Copy the same file to `resume.pdf` in the top folder. Old links to `/resume.pdf` still point there.
3. Commit and push. The "CV (PDF)" link on the page does not need to change.

## Preview the site locally

You need Ruby 3.3 and Bundler. On this laptop, Nix provides them.

1. Open a shell with Ruby and the build tools:

   ```sh
   nix-shell -I nixpkgs=channel:nixos-25.05 -p ruby_3_3 pkg-config openssl libyaml libffi zlib gnumake gcc
   ```

2. Install the gems once:

   ```sh
   bundle config set --local path vendor/bundle
   bundle install
   ```

3. Start the server:

   ```sh
   bundle exec jekyll serve
   ```

4. Open <http://localhost:4000>. The page reloads when you save a file.

## Check links

Run this after a build. It checks internal and external links.

```sh
bundle exec htmlproofer ./_site
```

If it says it cannot find `libcurl`, point it at the Nix curl library:

```sh
LD_LIBRARY_PATH=$(nix-build -I nixpkgs=channel:nixos-25.05 '<nixpkgs>' -A curl.out --no-out-link)/lib bundle exec htmlproofer ./_site
```
