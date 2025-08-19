# About

This is my personal site repo currently accessible at [demoni.cc](https://demoni.cc/). 

# Instructions

## development

You want to run the tailwind server and zola's server at the same time. You can do this in two terminals.

To run tailwind server:
`npx @tailwindcss/cli -i ./styles/styles.css -o ./static/styles/styles.css --watch` where ./styles/styles.css contains the tag `@import "tailwindcss";` and ./static/styles/styles.css is the file you want to refer to in zola.

To run the zola server:
`zola serve` on the project's directory.


