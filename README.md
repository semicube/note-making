# Note Making

1. Gemini Conversation of making your initial syllabus draft to be more structured: https://gemini.google.com/app/5f1586445c0c7f82

2. Then we took the final draft from that Gemini conversation into antigravity and made syllabus.tex file. I have attached the final `syllabus.tex` (+ `syllabus.pdf` output as well) and the antigravity conversation in [antigravity-syllabus-convo.md](antigravity-syllabus-convo.md).

3. Then we took the part for module 1 from syllabus.tex and started a new antigravity conversation to make notes for module 1. I have attached the output it gave in `mod1.tex` (note: *there are some errors in this latex file but it can compile into a pdf*) and the antigravity conversation in [antigravity-mod1-convo.md](antigravity-mod1-convo.md).

I've also attached `gatenotes.sty` file used in step 3

---

Also you don't have to use the same sty file I've made. You can use your own modified ones. You can also find anything interesting online (eg, I found these three: [Example 1](https://letx.app/templates/assignments/math-lecture-notes/), [Example 2](https://letx.app/templates/assignments/capstone-project-report/) and [Example 3](https://www.overleaf.com/latex/templates/lecture-notes/fqrcrzrkynpp) which looked nice). 

You can either the example ones or my sty file and modify them as you wish (eg, *"Change the title from 'Gate tip' to just 'tip'"* or *"Increase the font size of the sections titles"* etc). Or you can try to create your own from scratch using Gemini (eg. *"Create me a good modern, clean looking latex template for me to use for taking notes, use colored boxes in the template"*) and modify it as you like.

---

## Also before all that:

1. **Install Latex Workshop in VSCode.** And add these settings in your `settings.json`:

```json
    // Latex Workshop
    "latex-workshop.latex.recipe.default": "latexmk",
    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-f",
                "-pdf",
                "-outdir=%OUTDIR%", 
                "%DOC%"
            ],
            "env": {}
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "latexmk",
            "tools": [
                "latexmk"
            ]
        }
    ],
    "latex-workshop.latex.outDir": "./build",
    "latex-workshop.view.pdf.viewer": "tab",
    "latex-workshop.view.pdf.color.dark.backgroundColor": "#2d2d2d",
    "latex-workshop.view.pdf.color.light.backgroundColor": "#f3f3f3",
    "latex-workshop.view.pdf.color.dark.pageBorderColor": "#2d2d2d",
    "latex-workshop.view.pdf.color.light.pageBorderColor": "#f3f3f3",
    "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
    "latex-workshop.message.error.show": false,
    "latex-workshop.message.warning.show": false,
    "latex-workshop.latex.autoClean.run": "never",
    "latex-workshop.latex.autoBuild.run": "onFileChange",
    "latex-workshop.latex.autoBuild.cleanAndRetry.enabled": false,
    "latex-workshop.showContextMenu": true,
```

This organizes all the build files and pdf into a build folder + Gives you the pdf output even there's some errors in the latex file (like how overleaf does)


2. **Learn just bare-BARE basics of Latex**, things like 

   - How is a latex document structured.
   - What are `\section`, `\subsection`, `\subsubsection`'s. 
   - How do you create list items (using `\begin{itemize} ... \end{itemize}`) . 
   - How to make texts bold or in italics (using `\textbf{...}` and `\textit{...}`)
   - What is `\vspace`.
   - How do you start the rest of the text in a new page? (using `\newpage`)
   - How to add images.
   - *etc...*
