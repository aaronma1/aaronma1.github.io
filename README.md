# aaronma1.github.io

Source for Aaron Ma's website: <https://aaronma1.github.io>.

The page is `index.md`. GitHub Pages builds it with Jekyll and the minima theme. Styles are in `assets/css/style.scss`.

## Add a news item

1. Open `index.md`.
2. Find the `## News` section.
3. Add a new line at the top of the list, newest first:

   ```markdown
   - **Month Year:** What happened.
   ```

4. Commit and push. The live site updates in a minute or two.

## Add a paper

1. Open `index.md`.
2. Find the `## Publications` section.
3. Copy the template in the comment under `*Coming soon.*`. Paste it above the comment.
4. Fill in the title, authors, venue, year, and links. Remove any link you do not have.
5. Delete the `*Coming soon.*` line when you add the first paper.
6. Commit and push.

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

If it says it cannot find `libcurl`, add `curl` to the `nix-shell -p` list.
