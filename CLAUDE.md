# Grav Common Cartridge Converter

Converts a Common Cartridge course export (.imscc, from Canvas, Moodle, Blackboard, Brightspace, Sakai …) into Grav
pages for Open Course Space or Grav Helios Course Hub, or into Standard Markdown. A Docsify-This or Starter Kit
destination converts for Open Course Space, then sends the result to the live Grav Docsify Bridge for the Docsify
version. It runs on PHP with no build step: `index.html` is the web form, `convert.php` makes the zip,
`preview.php` shows a preview, and `src/` holds the work:

- `CartridgeParser.php` – reads imsmanifest.xml and the course files: title, modules, pages, files, links
- `ContentConverter.php` – turns each page's HTML into Markdown
- `CourseHubBuilder.php` – lays out the Grav course (modules, essentials, resources, syllabus), writes the
  conversion notes and builds the zip
- `Helpers.php` – small shared helpers

## Tests

Run before every commit:

```bash
php tests/check.php
```

Each check converts a sample course from `tests/samples/` and compares the result with its saved output in
`tests/expected/`. The tests work offline, so nothing on the web can make them fail. When a change alters the output
on purpose, look at the differences, then save the new output with `php tests/check.php --update` and commit
`tests/expected/` along with the change.

The samples are seven openly licensed courses. All but the tiny `single-page.imscc` are small copies: images
shrunk to 160px wide and other large files replaced with a placeholder of the same name, which doesn't change the
converted text. Never use their output for demo sites, as the images are tiny. `tests/samples/ATTRIBUTION.txt`
credits every course. To test a new case, add a check to the `$checks` list in `tests/check.php`.

## All test courses

The full exports of all 35 test courses (1.5 GB, most not openly licensed, so never add them here) are kept
outside this repo, in `~/Desktop/cc-test imports`. To run every course through the converter and look for errors
and warnings:

```bash
php cli-test.php
```

To convert one course with the web form's settings (options at the top of `cli.php`):

```bash
php cli.php "$HOME/Desktop/cc-test imports/allyworkshop.imscc" /tmp/ally
```

To go on to Docsify-This, run an Open Course Space conversion through the Grav Docsify Bridge (the
`grav-docsify-bridge` repo):

```bash
php ../grav-docsify-bridge/cli-test.php course2docsify /tmp/ally/pages/<course folder> /tmp/ally-docsify clean
```

The separate `docsify-common-cartridge-converter` repo is being retired; make changes here.

## Working with Paul

- Paul makes all commits and pushes, and deploys to grav-common-cartridge-converter.hibbittsdesign.org. Suggest a
  commit message as one plain sentence, with no colon.
- Keep code readable for junior and intermediate developers: plain steps, clear names, brief comments on why
  – plain if/else steps, no `??`, arrow functions or template literals.
- `assets/shared.css` (also used on hibbittsdesign.org) is a copy kept the same by hand: after changing it, copy it to
  the other repos. The shared tools look, `tools.css`, has one copy, in the grav-converters repo (the tools page);
  this page links it from tools.hibbittsdesign.org with a `?v=` number, bumped on every page after changing it. A page's own styles stay
  in its `<style>` block.
- Use en dashes (–), never em dashes, in anything people read, including conversion notes.
- Say "web server", never a bare "server".
- Never work around a website's bot check; if a site refuses, stop.
