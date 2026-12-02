# Portfolio

Source for [ahsan-omics.github.io](https://ahsan-omics.github.io/portfolio/).

One hand written `index.html`. No framework, no build step, no dependencies to
install. Everything renders from the HTML itself, so the page works with
JavaScript switched off and search engines see the full text rather than an
empty shell. The only JavaScript is the theme toggle and the nav highlight, and
both are optional extras.

```
index.html                  the whole site, markup and styles
profile.jpg                 profile photo, square crop
Muhammad_Ahsan_Rafi_CV.pdf  the CV the Download button serves
shots/                      figures pulled from the project repositories
```

## Editing it

Everything is in `index.html`. The colours are CSS custom properties at the top
of the `<style>` block, set once for light mode and overridden twice for dark
(once for the system setting, once for the manual toggle). Change a value in all
three places or the toggle will disagree with the system.

To check a change before pushing, open the file in a browser. There is nothing
to compile.

## Updating the CV

Replace `Muhammad_Ahsan_Rafi_CV.pdf` with the new file under the same name and
both Download buttons pick it up.
