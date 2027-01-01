
<br/>
<div align="center">
  <img width="380px" src="https://raw.githubusercontent.com/viatsko/awesome-vscode/master/awesome-vscode-logo.png">
</div>
<br/>
<div align="center">

A curated list of delightful <a href="https://code.visualstudio.com/">Visual Studio Code</a>
packages and resources. For more awesomeness, check
out <a href="https://github.com/sindresorhus/awesome">awesome</a>.
<br/>
<br/>
<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"/></a>
<a href="https://github.com/viatsko/awesome-vscode/actions/workflows/links.yml"><img src="https://github.com/viatsko/awesome-vscode/actions/workflows/links.yml/badge.svg" alt="Links Status"/></a>
</div>
<br/>

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Official](#official)
- [Syntax](#syntax)
- [Migrating from other editors](#migrating-from-other-editors)
  - [Migrating from Vim](#migrating-from-vim)
  - [VSCode Neovim](#vscode-neovim)
  - [Migrating from Atom](#migrating-from-atom)
  - [Migrating from Emacs](#migrating-from-emacs)
  - [Migrating from Sublime Text](#migrating-from-sublime-text)
  - [Migrating from Visual Studio](#migrating-from-visual-studio)
  - [Migrating from Intellij IDEA](#migrating-from-intellij-idea)
  - [Migrating from Xcode](#migrating-from-xcode)
  - [Camel Humps](#camel-humps)
- [Using VS Code with particular technologies](#using-vs-code-with-particular-technologies)
- [Lint and IntelliSense](#lint-and-intellisense)
  - [1C](#1c)
  - [AutoHotkey](#autohotkey)
    - [AutoHotkey Plus](#autohotkey-plus)
  - [Bash](#bash)
    - [Bash IDE](#bash-ide)
    - [Bash Debug](#bash-debug)
    - [Shellman](#shellman)
  - [Bicep](#bicep)
  - [C++](#c)
      - [More](#more)
  - [C\#, ASP .NET and .NET Core](#c-asp-net-and-net-core)
  - [Clojure](#clojure)
    - [Calva](#calva)
  - [CSS](#css)
    - [CSS Peek](#css-peek)
  - [Go](#go)
  - [GraphQL](#graphql)
  - [Groovy](#groovy)
  - [Haskell](#haskell)
  - [HLSL](#hlsl)
  - [Java](#java)
  - [JavaScript](#javascript)
    - [Linters](#linters)
    - [Framework-specific](#framework-specific)
    - [Facebook Flow](#facebook-flow)
    - [TypeScript](#typescript)
  - [Kubernetes](#kubernetes)
  - [Lua](#lua)
  - [MATLAB](#matlab)
  - [Markdown](#markdown)
    - [markdownlint](#markdownlint)
    - [Markdown All in One](#markdown-all-in-one)
    - [Markdown Emoji](#markdown-emoji)
    - [Markdown Preview Enhanced](#markdown-preview-enhanced)
    - [MEO](#meo)
  - [OCaml / ReasonML](#ocaml--reasonml)
  - [PHP](#php)
    - [PHP Tools](#php-tools)
    - [IntelliSense](#intellisense)
    - [Laravel](#laravel)
    - [Twig](#twig)
    - [Smarty](#smarty)
      - [Smarty Template Support](#smarty-template-support)
    - [Other extensions](#other-extensions)
    - [Read more](#read-more)
  - [POV-Ray](#pov-ray)
  - [PowerShell](#powershell)
  - [Python](#python)
  - [R](#r)
  - [Ruby](#ruby)
  - [Rust](#rust)
  - [Shell](#shell)
  - [Terraform](#terraform)
  - [Zig](#zig)
- [GitHub](#github)
  - [GistPad](#gistpad)
  - [GitHub Actions](#github-actions)
  - [GitHub Pull Request Monitor](#github-pull-request-monitor)
  - [GitHub Pull Requests and Issues](#github-pull-requests-and-issues)
  - [GitHub Repositories](#github-repositories)
- [Productivity](#productivity)
  - [Azure Cosmos DB](#azure-cosmos-db)
  - [Azure IoT Toolkit](#azure-iot-toolkit)
  - [Better Comments](#better-comments)
  - [Bookmarks](#bookmarks)
  - [Clipboard Manager](#clipboard-manager)
  - [Color Tabs](#color-tabs)
  - [Dendron](#dendron)
  - [DevDb](#devdb)
  - [Duplicate Action](#duplicate-action)
  - [ES JS Snippets](#es-js-snippets)
  - [Git History](#git-history)
  - [GitHub Copilot](#github-copilot)
  - [gitignore](#gitignore)
  - [GitLab Workflow](#gitlab-workflow)
  - [GitLens](#gitlens)
  - [GitLink](#gitlink)
  - [Git Project Manager](#git-project-manager)
  - [Gradle Tasks](#gradle-tasks)
  - [Hex Editor](#hex-editor)
  - [httpYac](#httpyac)
  - [i18n Ally](#i18n-ally)
  - [Import Cost](#import-cost)
  - [Instant Markdown](#instant-markdown)
  - [Jira and Bitbucket](#jira-and-bitbucket)
  - [Kanban](#kanban)
  - [Keploy](#keploy)
  - [Live Server](#live-server)
  - [Microsoft Edge Tools](#microsoft-edge-tools)
  - [MongoDB for VS Code](#mongodb-for-vs-code)
  - [ngrok for VSCode](#ngrok-for-vscode)
  - [npm Intellisense](#npm-intellisense)
  - [Parameter Hints](#parameter-hints)
  - [Partial Diff](#partial-diff)
  - [Paste JSON as Code](#paste-json-as-code)
  - [Path Autocomplete](#path-autocomplete)
  - [Path IntelliSense](#path-intellisense)
  - [Peacock](#peacock)
  - [Print](#print)
  - [Project Dashboard](#project-dashboard)
  - [Project Manager](#project-manager)
  - [Rainbow CSV](#rainbow-csv)
  - [Remote Development](#remote-development)
  - [REST Client](#rest-client)
  - [SemanticDiff](#semanticdiff)
  - [SonarQube for IDE](#sonarqube-for-ide)
  - [Text Power Tools](#text-power-tools)
  - [Timing](#timing)
  - [Todo Tree](#todo-tree)
  - [Toggle](#toggle)
  - [Toggle Quotes](#toggle-quotes)
  - [Trunk](#trunk)
  - [twinny](#twinny)
  - [Typescript Destructure](#typescript-destructure)
  - [WakaTime](#wakatime)
- [Pair programming](#pair-programming)
  - [Live Share](#live-share)
- [Formatting & Beautification](#formatting--beautification)
  - [Auto Rename Tag](#auto-rename-tag)
  - [Better Align](#better-align)
  - [html2pug](#html2pug)
  - [Paste and Indent](#paste-and-indent)
  - [Sort Lines](#sort-lines)
  - [Surround](#surround)
  - [Wrap Selection](#wrap-selection)
  - [Formatting Toggle](#formatting-toggle)
  - [shell-format](#shell-format)
  - [Vscode Google Translate](#vscode-google-translate)
  - [Explorer Icons](#explorer-icons)
    - [City Lights Icons](#city-lights-icons)
    - [Material Icon Theme](#material-icon-theme)
    - [VSCode Icons](#vscode-icons)
- [Uncategorized](#uncategorized)
  - [AudioLens](#audiolens)
  - [carbon-now-sh](#carbon-now-sh)
  - [Claude Code Manager](#claude-code-manager)
  - [CodeRoad](#coderoad)
  - [Code Runner](#code-runner)
  - [Code Time](#code-time)
  - [Color Highlight](#color-highlight)
  - [Dash](#dash)
  - [Document Viewer](#document-viewer)
  - [Editor Config for VS Code](#editor-config-for-vs-code)
  - [Edit with Shell Command](#edit-with-shell-command)
  - [Indent Rainbow](#indent-rainbow)
  - [Interface generator](#interface-generator)
  - [iTerm2 Theme Sync](#iterm2-theme-sync)
  - [JFrog](#jfrog)
  - [Mysti](#mysti)
  - [Output Colorizer](#output-colorizer)
  - [Password Generator](#password-generator)
  - [PlatformIO IDE](#platformio-ide)
  - [Polacode](#polacode)
  - [Quokka](#quokka)
  - [Runner](#runner)
  - [SARIF Explorer](#sarif-explorer)
  - [SFTP](#sftp)
  - [SVG](#svg)
  - [Text Marker (Highlighter)](#text-marker-highlighter)
- [Themes](#themes)
  - [Syntax](#syntax-1)
    - [2077 theme by Endormi](#2077-theme-by-endormi)
    - [An Old Hope Theme by Dustin Sanders](#an-old-hope-theme-by-dustin-sanders)
    - [Ariake Dark by wart](#ariake-dark-by-wart)
    - [Atomize by emroussel](#atomize-by-emroussel)
    - [Atom One Dark Theme by Mahmoud Ali](#atom-one-dark-theme-by-mahmoud-ali)
    - [Ayu by teabyii](#ayu-by-teabyii)
    - [Captain Sweetheart by ultradracula](#captain-sweetheart-by-ultradracula)
    - [City Lights by Yummygum](#city-lights-by-yummygum)
    - [Cobalt2 Theme Official by Wes Bos](#cobalt2-theme-official-by-wes-bos)
    - [Dracula Official by Dracula Theme](#dracula-official-by-dracula-theme)
    - [Edge by Bogdan Lazar](#edge-by-bogdan-lazar)
    - [Eva Theme by fisheva](#eva-theme-by-fisheva)
    - [Fairy Floss by nopjmp and sailorhg](#fairy-floss-by-nopjmp-and-sailorhg)
    - [GitHub Theme by GitHub](#github-theme-by-github)
    - [GitHub Theme by Thomas Pink](#github-theme-by-thomas-pink)
    - [Jellybeans Theme by Dimitar Nonov](#jellybeans-theme-by-dimitar-nonov)
    - [Material Palenight Theme by whizkydee](#material-palenight-theme-by-whizkydee)
    - [Monokai Pro by monokai (commercial)](#monokai-pro-by-monokai-commercial)
    - [Night Owl by Sarah Drasner](#night-owl-by-sarah-drasner)
    - [Niketa Theme by Dejan Toteff](#niketa-theme-by-dejan-toteff)
    - [Nord by arcticicestudio](#nord-by-arcticicestudio)
    - [Omni by Rocketseat](#omni-by-rocketseat)
    - [One Dark Pro by Binaryify](#one-dark-pro-by-binaryify)
    - [One Monokai by azemoh](#one-monokai-by-azemoh)
    - [Plastic by Will Stone](#plastic-by-will-stone)
    - [Rainglow by Dayle Rees](#rainglow-by-dayle-rees)
    - [Relaxed Theme by Michael Kühnel](#relaxed-theme-by-michael-kühnel)
    - [Shades of Purple by Ahmad Awais](#shades-of-purple-by-ahmad-awais)
    - [Slime Theme by smlombardi](#slime-theme-by-smlombardi)
    - [Vira Theme by Vira](#vira-theme-by-vira)
- [People to Follow](#people-to-follow)
- [Resources for extension developers](#resources-for-extension-developers)
  - [Documentation](#documentation)
  - [Libraries](#libraries)
  - [Tools](#tools)
- [Online Courses](#online-courses)
  - [Visual Studio Code Power User Course (commercial)](#visual-studio-code-power-user-course-commercial)
- [Contribute](#contribute)
- [License](#license)

# Official

- [Official website](https://code.visualstudio.com/)
- [Source code](https://github.com/microsoft/vscode) on GitHub
- [Releases (stable channel)](https://code.visualstudio.com/download)
- [Releases (insiders channel)](https://code.visualstudio.com/insiders)
- [Monthly iteration plans](https://github.com/Microsoft/vscode/issues?utf8=%E2%9C%93&q=label%3Aiteration-plan+)

# Syntax

Language packages extend the editor with syntax highlighting and/or snippets for a specific language or file format.

- [Arduino](https://marketplace.visualstudio.com/items?itemName=vscode-arduino.vscode-arduino-community)
- [Befunge](https://marketplace.visualstudio.com/items?itemName=kagof.befunge)
- [Blink (Nuke Tools)](https://marketplace.visualstudio.com/items?itemName=virgilsisoe.nuke-tools)
- [Bolt](https://marketplace.visualstudio.com/items?itemName=smkamranqadri.vscode-bolt-language)
- [Bond](https://marketplace.visualstudio.com/items?itemName=yiwwan.vscode-bond)
- [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
- [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)
- [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code)
- [EJS](https://marketplace.visualstudio.com/items?itemName=QassimFarid.ejs-language-support)
- [Elixir (ElixirLS)](https://marketplace.visualstudio.com/items?itemName=JakeBecker.elixir-ls)
- [Elm](https://marketplace.visualstudio.com/items?itemName=Elmtooling.elm-ls-vscode)
- [Erlang](https://marketplace.visualstudio.com/items?itemName=pgourlain.erlang)
- [Essence](https://marketplace.visualstudio.com/items?itemName=essence.essence-language)
- [F#](https://marketplace.visualstudio.com/items?itemName=Ionide.Ionide-fsharp)
- [Flatbuffers](https://marketplace.visualstudio.com/items?itemName=gaborv.flatbuffers)
- [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter)
- [Fortran (Modern Fortran)](https://marketplace.visualstudio.com/items?itemName=fortran-lang.linter-gfortran)
- [Hack(HHVM)](https://marketplace.visualstudio.com/items?itemName=pranayagarwal.vscode-hack)
- [Handlebars](https://marketplace.visualstudio.com/items?itemName=andrejunges.Handlebars)
- [Hive SQL](https://marketplace.visualstudio.com/items?itemName=josephtbradley.hive-sql)
- [Julia](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia)
- [Kotlin](https://marketplace.visualstudio.com/items?itemName=fwcd.kotlin)
- [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
- [Mason](https://marketplace.visualstudio.com/items?itemName=viatsko.html-mason)
- [MATLAB](https://marketplace.visualstudio.com/items?itemName=MathWorks.language-matlab)
- [openHAB](https://marketplace.visualstudio.com/items?itemName=openhab.openhab)
- [Parser 3](https://marketplace.visualstudio.com/items?itemName=viatsko.parser3)
- [Pascal](https://marketplace.visualstudio.com/items?itemName=alefragnani.pascal), or [OmniPascal](https://marketplace.visualstudio.com/items?itemName=Wosi.omnipascal) (only for Windows)
- [Perl (perl-lsp)](https://marketplace.visualstudio.com/items?itemName=tree-sitter-perl.vscode-perl-lsp)
- [POV-Ray](https://marketplace.visualstudio.com/items?itemName=jmaxwilson.vscode-povray)
- [Protobuf](https://marketplace.visualstudio.com/items?itemName=peterj.proto)
- [Ruby](https://marketplace.visualstudio.com/items?itemName=Shopify.ruby-lsp)
- [Scala](https://marketplace.visualstudio.com/items?itemName=scalameta.metals)
- [Shaders (*HLSL*, *GLSL*, *Cg*) ](https://marketplace.visualstudio.com/items?itemName=slevesque.shader)
- [Stylus](https://marketplace.visualstudio.com/items?itemName=sysoev.language-stylus)
- [Swift](https://marketplace.visualstudio.com/items?itemName=swiftlang.swift-vscode)
- [VEX](https://marketplace.visualstudio.com/items?itemName=melmass.vex)
- [Wenyan](https://marketplace.visualstudio.com/items?itemName=antfu.wenyan-lang)
- [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
- [Zephir](https://marketplace.visualstudio.com/items?itemName=zephir-lang.zephir)

# Migrating from other editors

The VSCode team provides keymaps from popular editors, making the transition to VSCode almost seamless and easy.

## [Migrating from Vim](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)

> **Vim Mode** - The most popular Vim emulation for VS Code: modal editing, motions, and support for many popular Vim plugins.

## [VSCode Neovim](https://marketplace.visualstudio.com/items?itemName=asvetliakov.vscode-neovim)

> Uses a real embedded Neovim instance as the editor backend.

## [Migrating from Atom](https://marketplace.visualstudio.com/items?itemName=ms-vscode.atom-keybindings)

> Popular Atom key bindings for Visual Studio Code

## Migrating from Emacs

> **[Org Mode](https://marketplace.visualstudio.com/items?itemName=tootone.org-mode)** lets you edit `.org` outlines, promote or demote headings and cycle through TODO states in VS Code.

[Demo: changing a TODO state in Org Mode](https://raw.githubusercontent.com/vscode-org-mode/vscode-org-mode/master/img/screenshots/04_cycle_todo_status.gif)

## [Migrating from Sublime Text](https://marketplace.visualstudio.com/items?itemName=ms-vscode.sublime-keybindings)

> Popular Sublime Text key bindings for VS Code.

## [Migrating from Visual Studio](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vs-keybindings)

> Popular Visual Studio key bindings for VS Code.

## [Migrating from Intellij IDEA](https://marketplace.visualstudio.com/items?itemName=k--kato.intellij-idea-keybindings)

> Popular Intellij IDEA key bindings for VS Code.

## [Migrating from Xcode](https://marketplace.visualstudio.com/items?itemName=stevemoser.xcode-keybindings)

> Popular Xcode key bindings for VS Code.

## [Camel Humps](https://www.damirscorner.com/blog/posts/20190726-CamelHumpsNavigationInVsCode.html)

> Like with Visual Studio and Resharper or Intellij IDEA

# Using VS Code with particular technologies

Microsoft created a collection of recipes for using VS Code with particular technologies (mostly Web).

Make sure to visit it at [Microsoft/vscode-recipes](https://github.com/Microsoft/vscode-recipes)

# Lint and IntelliSense

In case the awesome nirvana that is linting has not yet been unleashed upon you:
> lint was the name originally given to a particular program that flagged some suspicious and non-portable constructs (likely to be bugs) in C language source code. The term is now applied generically to tools that flag suspicious usage in software written in any computer language.

Unlike some other editors, VS Code supports IntelliSense, linting, outline out-of-the-box and doesn't require any separate extension to run linter packages. Some linters are already integrated in VS Code, you can find the full list in the official documentation, [Languages](https://code.visualstudio.com/Docs/languages/overview) section.

## 1C

- [1C/OScript](https://marketplace.visualstudio.com/items?itemName=1c-syntax.language-1c-bsl) - rich 1С:Enterprise 8 (BSL) language support in VSC - add syntax highlighting to *.bsl и *.os files in VSC, add IntelliSense and syntax helper for 1С lang

## AutoHotkey

### [AutoHotkey Plus](https://marketplace.visualstudio.com/items?itemName=cweijan.vscode-autohotkey-plus)
> Syntax Highlighting, Snippets, Go to Definition, Signature helper and Code formatter

## Bash

### [Bash IDE](https://marketplace.visualstudio.com/items?itemName=mads-hartmann.bash-ide-vscode)
> A language server for Bash

### [Bash Debug](https://marketplace.visualstudio.com/items?itemName=rogalmic.bash-debug)
> A debugger extension for Bash scripts based on `bashdb`

![Bash Debug](screenshots/bash-debug.gif)

### [Shellman](https://marketplace.visualstudio.com/items?itemName=Remisa.shellman)
> Bash script snippets extension

![Shellman](screenshots/shellman.gif)

## Bicep

- [Bicep](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep) - Azure Bicep infrastructure-as-code language support (Microsoft).

## C++

- [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) - C/C++ IntelliSense, debugging and code browsing by [Microsoft](https://www.microsoft.com); see the [official docs](https://code.visualstudio.com/docs/languages/cpp)
- [Clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd) - Provides C/C++ language IDE features for VS Code using clangd: code completion, compile errors and warnings, go-to-definition and cross references, include management, code formatting, simple refactorings.
- [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) - Native debugger based on LLDB for C++, Rust and other compiled languages.

#### More

- [Microsoft's tutorial on using VSCode for remote C/C++ development](https://devblogs.microsoft.com/cppblog/vscode-cpp-may-2019-update/)

## C\#, ASP .NET and .NET Core

- [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) - C# extension by [Microsoft](https://www.microsoft.com), read [official documentation](https://code.visualstudio.com/docs/languages/csharp) for the details
- [C# Dev Tools](https://marketplace.visualstudio.com/items?itemName=JakubKozera.csharp-dev-tools) - C# and .NET tools for solution browsing, NuGet packages, testing, and language features.
- [MSBuild Project Tools](https://marketplace.visualstudio.com/items?itemName=tintoy.msbuild-project-tools)
- [VSCode Solution Explorer](https://marketplace.visualstudio.com/items?itemName=fernandoescolar.vscode-solution-explorer)
- [.NET Core Test Explorer](https://marketplace.visualstudio.com/items?itemName=formulahendry.dotnet-test-explorer)

![.NET Core Test Explorer](screenshots/net-core-test-explorer.gif)

## Clojure

### [Calva](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva)
> Integrated REPL, linting, inline eval, test runner, and more. Powered by Cider & nRepl.

![Calva](screenshots/calva.gif)

## CSS

### [CSS Peek](https://marketplace.visualstudio.com/items?itemName=pranaygp.vscode-css-peek)
> Peek or Jump to a CSS definition directly from HTML, just like in Brackets!

![CSS Peek](screenshots/css-peek.gif)

- [stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint) - Lint CSS/SCSS.
- [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) - Autocomplete, linting and hover previews for Tailwind CSS.
- [Autoprefixer](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-autoprefixer)
  Parse CSS,SCSS, LESS and add vendor prefixes automatically.
  ![Autoprefixer](screenshots/autoprefixer.gif)

- [Intellisense for CSS class names](https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion) - Provides CSS class name completion for the HTML class attribute based on the CSS files in your workspace. Also supports React's className attribute.

  ![Intellisense CSS class names](screenshots/intellisense-css-class-names.gif)

## Go

- [Go](https://marketplace.visualstudio.com/items?itemName=golang.Go) - Rich language support for the Go language.

## GraphQL

- [GraphQL: Language Feature Support](https://marketplace.visualstudio.com/items?itemName=GraphQL.vscode-graphql) - GraphQL syntax highlighting, validation, autocomplete and go-to-definition (GraphQL Foundation).

## Groovy

- [VsCode Groovy Lint](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-groovy-lint) - Groovy lint, format, prettify and auto-fix

![VsCode Groovy Lint](screenshots/vscode-groovy-lint.gif)

## Haskell

- [Haskell](https://marketplace.visualstudio.com/items?itemName=haskell.haskell) - Official Haskell support powered by the Haskell Language Server (HLS); supersedes the former Haskell IDE Engine and haskell-linter.

## HLSL

- [HLSL Tools](https://marketplace.visualstudio.com/items?itemName=TimGJones.hlsltools) - provides rich language support for editing HLSL files in VS Code
  ![Example of statement completion using HLSL Tools for VS Code](screenshots/example-of-statement-completion-using-hlsl-tools-for-vs-code.gif)

## Java

- [Language Support for Java(TM) by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)
- [Debugger for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug)
- [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)

- [Lombok](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-lombok)
- [Spring Boot Tools](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-spring-boot) - Spring Boot application development support (VMware).

## JavaScript

- [TS/JS postfix completion](https://marketplace.visualstudio.com/items?itemName=ipatalas.vscode-postfix-ts)

![TS/JS postfix completion demo](screenshots/ts-js-postfix-completion-demo.gif)

- [Babel JavaScript](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)

See the difference between these two [here](https://github.com/michaelgmcd/vscode-language-babel/issues/1)

- [Deno](https://marketplace.visualstudio.com/items?itemName=denoland.vscode-deno) - Official Deno language server support for the Deno runtime.

- [Playwright Test for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright) - Run, debug and record Playwright end-to-end tests (Microsoft).

### Linters

- [eslint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - Linter for [eslint](https://eslint.org/).
- [XO](https://marketplace.visualstudio.com/items?itemName=samverschueren.linter-xo) - Linter for [XO](https://github.com/xojs/xo).
- [AVA](https://marketplace.visualstudio.com/items?itemName=samverschueren.ava) - Snippets for [AVA](https://github.com/avajs/ava).
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - Opinionated code formatter for [Prettier](https://github.com/prettier/prettier-vscode).
- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) - Spelling Checker for Visual Studio Code (English). Also supports other languages via external extensions.

- [Schema.org Snippets](https://marketplace.visualstudio.com/items?itemName=austinleegordon.vscode-schema-dot-org) - Snippets for [Schema.org](https://schema.org/).

### Framework-specific

- [Svelte for VS Code](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode) - Official Svelte language support (syntax highlighting, diagnostics, IntelliSense).
- [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) - Official Vue language support (Volar). Supersedes Vetur, which is now in maintenance mode.

### Facebook Flow

- [Flow Language Support](https://marketplace.visualstudio.com/items?itemName=flowtype.flow-for-vscode) - provides all the functionality you would expect — linting, intellisense, type tooltips and click-to-definition

### TypeScript

- [Pretty TypeScript Errors](https://marketplace.visualstudio.com/items?itemName=yoavbls.pretty-ts-errors) - Makes TypeScript errors prettier and human-readable.

- TSLint reached end-of-life in 2019 — use [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) with [typescript-eslint](https://typescript-eslint.io/) to lint TypeScript.

## Kubernetes

- [Kubernetes](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools) - Develop, deploy and debug Kubernetes applications, and browse clusters (Microsoft).

## Lua

- [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) - Lua language server with IntelliSense, diagnostics, formatting and more (LuaLS).

## [MATLAB](https://marketplace.visualstudio.com/items?itemName=MathWorks.language-matlab)
> This extension provides support for editing MATLAB® code in Visual Studio® Code and includes features such as syntax highlighting, code analysis, navigation support, and more.

Without MATLAB installed:
   - Syntax highlighting
   - Code snippets
   - Commenting
   - Code folding

![Without MATLAB Installed](screenshots/without-matlab-installed.gif)

With MATLAB installed:
   - Automatic code completion
   - Source code formatting (document formatting)
   - Code navigation
   - Code analysis, such as continuous code checking and automatic fixes

![MATLAB Installed](screenshots/matlab-installed.gif)

## Markdown

### [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)

> Linter for [markdownlint](https://github.com/DavidAnson/markdownlint).

### [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

> All-in-one markdown plugin (keyboard shortcuts, table of contents, auto preview, list editing and more)

![Markdown All in One](screenshots/markdown-all-in-one.gif)

### [Markdown Emoji](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-emoji)
> Adds emoji syntax support to VS Code's built-in Markdown preview

![Markdown Emoji](screenshots/markdown-emoji.png)

### [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)

> Markdown Preview Enhanced is an extension that provides you with many useful functionalities such as automatic scroll sync, math typesetting, mermaid, PlantUML, pandoc, PDF export, code chunk, presentation writer, etc. A lot of its ideas are inspired by Markdown Preview Plus and RStudio Markdown.

### [MEO](https://marketplace.visualstudio.com/items?itemName=vadimmelnicuk.meo)

> A markdown editor with a single-tab live/source toggle for distraction-free writing.

## OCaml / ReasonML

- [OCaml Platform](https://marketplace.visualstudio.com/items?itemName=ocamllabs.ocaml-platform) - Official OCaml and ReasonML language support.

## PHP

### [PHP Tools](https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode)

> Rich language support for the PHP language: linting, debugging, intellisense, auto-completion, code formatting, refactoring, unit testing, profiling, and more.

![PHP Tools Intellisense demo screenshot](screenshots/php-tools-intellisense-demo-screenshot.gif)

### IntelliSense

- [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client) - The de-facto standard PHP language server: autocompletion, diagnostics, go-to-definition and more. (The former PHP IntelliSense by felixfbecker is deprecated.)

### Laravel

- [Laravel 5 Snippets](https://marketplace.visualstudio.com/items?itemName=onecentlin.laravel5-snippets) - Laravel 5 snippets for Visual Studio Code
- [Laravel Blade Snippets](https://marketplace.visualstudio.com/items?itemName=onecentlin.laravel-blade) - Laravel blade snippets and syntax highlight support

![Laravel blade snippets and syntax highlight support animation](screenshots/laravel-blade-snippets-and-syntax-highlight-support-animation.gif)

- [Laravel Artisan](https://marketplace.visualstudio.com/items?itemName=ryannaddy.laravel-artisan) - Laravel Artisan commands within Visual Studio Code

![Laravel Artisan commands within Visual Studio Code animation](screenshots/laravel-artisan-commands-within-visual-studio-code-animation.gif)

- [DotENV](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv) - Support for dotenv file syntax

![Support for dotenv file syntax screenshot](screenshots/support-for-dotenv-file-syntax-screenshot.png)

- [Laravel Pint](https://marketplace.visualstudio.com/items?itemName=open-southeners.laravel-pint) - Run and configure Laravel Pint, the opinionated PHP code-style fixer for Laravel.

### Twig

- [Twig Language 2](https://marketplace.visualstudio.com/items?itemName=mblode.twig-language-2)

To enable Emmet support in .twig files, you'll need to have the following in your settings:

```json
{
  "emmet.includeLanguages": {
    "twig": "html"
  }
}
```

### Smarty

#### [Smarty Template Support](https://marketplace.visualstudio.com/items?itemName=aswinkumar863.smarty-template-support)
> Smarty template support with formatting, folding, snippets, syntax highlighting and more.

![Smarty Template Support](screenshots/smarty-template-support.gif)

### Other extensions

- [Composer](https://marketplace.visualstudio.com/items?itemName=ikappas.composer)
- [Format HTML in PHP](https://marketplace.visualstudio.com/items?itemName=rifi2k.format-html-in-php) - Formatting for the HTML in PHP files. Runs before the save action so you can still have a PHP formatter.

![Format HTML in PHP](screenshots/format-html-in-php.gif)

- [PHP Create Class](https://marketplace.visualstudio.com/items?itemName=jaguadoromero.vscode-php-create-class) - Create PHP classes, interfaces, traits and enums from the context menu.
- [php cs fixer](https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer) - PHP CS Fixer extension for VS Code, php formatter, php code beautify tool
- [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) - XDebug extension for Visual Studio Code
- [PHP DocBlocker](https://marketplace.visualstudio.com/items?itemName=neilbrayfield.php-docblocker)
- [phpfmt](https://marketplace.visualstudio.com/items?itemName=kokororin.vscode-phpfmt) - phpfmt for Visual Studio Code
- [PHP Sniffer & Beautifier](https://marketplace.visualstudio.com/items?itemName=ValeryanM.vscode-phpsab) - PHP_CodeSniffer and PHP CS Beautifier integration, with workspace ruleset detection.

### Read more

- [Configuring Visual Studio Code for Drupal](https://www.drupal.org/docs/develop/development-tools/configuring-visual-studio-code)

## POV-Ray

- [POV-Ray](https://marketplace.visualstudio.com/items?itemName=jmaxwilson.vscode-povray) - Persistence of Vision Ray Tracer (POV-Ray) Extension, includes Syntax Highlighting and Snippets for common POV-Ray scene elements, Render the current scene from within Visual Studio Code

![Animated GIF of POV-Ray in Visual Studio Code](screenshots/animated-gif-of-pov-ray-in-visual-studio-code.gif)

## PowerShell

- [PowerShell](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell) - Official PowerShell language support, IntelliSense and debugging (Microsoft).

## Python

- [Data Wrangler](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.datawrangler) - Explore, clean and transform data frames with a visual interface (Microsoft).
- [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) - Jupyter notebook support, interactive programming and computing (Microsoft).
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) - Microsoft's fast, feature-rich language server for Python (type checking, IntelliSense, auto-imports).
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) - Linting, Debugging (multi threaded, web apps), Intellisense, auto-completion, code formatting, snippets, unit testing, and more.
- [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) - An extremely fast Python linter and formatter by Astral.

## R

- [R](https://marketplace.visualstudio.com/items?itemName=REditorSupport.r) - R language support with IntelliSense, debugging, R terminal, plot viewer and more.

## Ruby

- [endwise](https://marketplace.visualstudio.com/items?itemName=kaiwood.endwise) - Automatically add `end` to Ruby code blocks as you type.

## Rust

- [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) - Linting, auto-completion, code formatting, snippets and more

## Shell

- [ShellCheck](https://marketplace.visualstudio.com/items?itemName=timonwong.shellcheck) - Integrates ShellCheck to lint shell scripts.

## Terraform

- [Terraform](https://marketplace.visualstudio.com/items?itemName=hashicorp.terraform) - Syntax highlighting, linting, formatting, and validation for Hashicorp's Terraform

## Zig

- [Zig Language](https://marketplace.visualstudio.com/items?itemName=ziglang.vscode-zig) - Official Zig language support.

# GitHub

## [GistPad](https://marketplace.visualstudio.com/items?itemName=vsls-contrib.gistfs)

> Allows you to manage GitHub Gists entirely within the editor. You can open, create, delete, fork, star and clone gists, and then seamlessly begin editing files as if they were local. It's like your very own developer library for building and referencing code snippets, commonly used config/scripts, programming-related notes/documentation, and interactive samples.

![GistPad gist management](screenshots/gistpad-gist-management.gif)

## [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=github.vscode-github-actions)

> Shows GitHub Actions workflows and runs

## [GitHub Pull Request Monitor](https://marketplace.visualstudio.com/items?itemName=erichbehrens.pull-request-monitor)

> This extension uses the GitHub api to monitor the state of your pull requests and let you know when it's time to merge or if someone requested changes.

![GitHub Pull Request Monitor](screenshots/github-pull-request-monitor.png)

## [GitHub Pull Requests and Issues](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)

> Review and manage GitHub pull requests and issues

## [GitHub Repositories](https://marketplace.visualstudio.com/items?itemName=GitHub.remotehub)

> Remotely browse and edit any GitHub repository

# Productivity

## [Azure Cosmos DB](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-cosmosdb)

> Browse your database inside the vs code editor

![Browse your database inside the vs code editor animation](screenshots/browse-your-database-inside-the-vs-code-editor-animation.gif)

## [Azure IoT Toolkit](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit)

> Everything you need for the Azure IoT development: Interact with Azure IoT Hub, manage devices connected to Azure IoT Hub, and develop with code snippets for Azure IoT Hub

![Code snippets for Azure IoT Hub screenshot](screenshots/code-snippets-for-azure-iot-hub-screenshot.png)

## [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)

> The Better Comments extension will help you create more human-friendly comments in your code.

## [Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks)

> Mark lines and jump to them

## [Clipboard Manager](https://marketplace.visualstudio.com/items?itemName=EdgardMessias.clipboard-manager)

> Keeps a history of your copies and cuts so you can pick any earlier entry to paste again.

## [Color Tabs](https://marketplace.visualstudio.com/items?itemName=orepor.color-tabs-vscode-ext)

> An extension for big projects or monorepos that colors your tab/titlebar based on the current package

![Color your tabs and/or titlebar based on regex](screenshots/color-your-tabs-and-or-titlebar-based-on-regex.gif)

## [Dendron](https://marketplace.visualstudio.com/items?itemName=dendron.dendron)

> An extension that can turn Visual Studio Code into a PKM tool, with excellent UX, using Markdown files to organize and reference any amount of knowledge. Whether you organize your notes with PARA or Zettelkasten, link notes together like Roam, or simply create notes in an ad-hoc manner, Dendron can help. Think of it as a second brain to help you make sense of all the information you care about. Bonus: Dendron can also publish a static site via NextJS if also using `dendron-cli`.

![dendron.dendron](screenshots/dendron-dendron.gif)

## [DevDb](https://marketplace.visualstudio.com/items?itemName=damms005.devdb)

> A zero-config database GUI that auto-loads and lets you browse your database directly inside VS Code.

## [Duplicate Action](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-duplicate)

> Ability to duplicate files and directories.

## [ES JS Snippets](https://marketplace.visualstudio.com/items?itemName=r5n.es-js-snippets)

> Maintained fork of the ES7 React/Redux/React-Native snippets, with snippets for modern JavaScript, TypeScript, React, and related libraries.

## [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)

> View git log, file or line History

## [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)

> AI pair programmer that suggests whole lines and functions as you type, with an in-editor chat.

## [gitignore](https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore)

> Add `.gitignore` files from the github/gitignore templates, with language support for `.gitignore` files.

## [GitLab Workflow](https://marketplace.visualstudio.com/items?itemName=gitlab.gitlab-workflow)
> Adds a GitLab sidebar icon to view issues, merge requests and other GitLab resources.  You can also view the results of your GitLab CI/CD pipeline and check the syntax of your `.gitlab-ci.yml`.

## [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

> Provides Git CodeLens information (most recent commit, # of authors), on-demand inline blame annotations, status bar blame information, file and blame history explorers, and commands to compare changes with the working tree or previous versions.

![GitLens inline git information animation](screenshots/gitlens-inline-git-information-animation.gif)

## [GitLink](https://marketplace.visualstudio.com/items?itemName=qezhu.gitlink)

> GoTo current file's online link in browser and Copy the link in clipboard.

![GoTo current file online animation](screenshots/goto-current-file-online-animation.gif)

## [Git Project Manager](https://marketplace.visualstudio.com/items?itemName=felipecaputo.git-project-manager)

> Automatically indexes your git projects and lets you easily toggle between them

## [Gradle Tasks](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-gradle)

> Run gradle tasks in VS Code.

![Gradle Tasks](screenshots/gradle-tasks.png)

## [Hex Editor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.hexeditor)

> Microsoft's hex editor for viewing and editing binary files.

## [httpYac](https://marketplace.visualstudio.com/items?itemName=anweber.vscode-httpyac)

> Send HTTP, REST, GraphQL, gRPC, WebSocket and MQTT requests directly from VS Code.

## [i18n Ally](https://marketplace.visualstudio.com/items?itemName=Lokalise.i18n-ally)

> 🌍 All in one i18n extension for VSCode

![i18n Ally](screenshots/i18n-ally.png)

## [Import Cost](https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost)

> This extension will display inline in the editor the size of the imported package. The extension utilizes webpack with babili-webpack-plugin in order to detect the imported size.

## [Instant Markdown](https://marketplace.visualstudio.com/items?itemName=dbankier.vscode-instant-markdown)

>Simply, edit markdown documents in vscode and instantly preview it in your browser as you type.

![Instant Markdown Screencast](screenshots/instant-markdown-screencast.gif)

## [Jira and Bitbucket](https://marketplace.visualstudio.com/items?itemName=Atlassian.atlascode)

> Bringing the power of Jira and Bitbucket to VS Code - With Atlassian for VS Code you can create and view issues, start work on issues, create pull requests, do code reviews, start builds, get build statuses and more!

![Jira and Bitbucket workflow](screenshots/jira-and-bitbucket-workflow.gif)

## [Kanban](https://marketplace.visualstudio.com/items?itemName=mkloubert.vscode-kanban)

![kanban](screenshots/kanban.gif)

> Simple Kanban board for use in Visual Studio Code, with time tracking and Markdown support.

## [Keploy](https://marketplace.visualstudio.com/items?itemName=Keploy.keployio)

> Generate unit tests and API tests with mocks from your application traffic.

## [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

> Launch a development local Server with live reload feature for static & dynamic pages.

![live-server](screenshots/live-server.gif)

## [Microsoft Edge Tools](https://marketplace.visualstudio.com/items?itemName=ms-edgedevtools.vscode-edge-devtools)

> Use the Microsoft Edge browser's DevTools (Elements, Network, Console) and an in-editor browser preview directly inside VS Code.

## [MongoDB for VS Code](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode)

> Connect to MongoDB, browse collections and run queries in playgrounds.

## [ngrok for VSCode](https://marketplace.visualstudio.com/items?itemName=philnash.ngrok-for-vscode)

> ngrok allows you to expose a web server running on your local machine to the internet. Just tell ngrok what port your web server is listening on. This extension allows you to control [ngrok](https://ngrok.com/) from the VSCode command palette

![ngrok for VSCode](screenshots/ngrok-for-vscode.gif)

## [npm Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.npm-intellisense)

> Visual Studio Code plugin that autocompletes npm modules in import statements.

![npm-intellisense](screenshots/npm-intellisense.gif)

## [Parameter Hints](https://marketplace.visualstudio.com/items?itemName=DominicVonk.parameter-hints)

> Provides parameter hints on function calls in JS/TS/PHP files.

![Parameter Hints](screenshots/parameter-hints.png)

## [Partial Diff](https://marketplace.visualstudio.com/items?itemName=ryu1kn.partial-diff)

> Compare (diff) text selections within a file, across different files, or to the clipboard

![Partial Diff](screenshots/partial-diff.gif)

## [Paste JSON as Code](https://marketplace.visualstudio.com/items?itemName=quicktype.quicktype)

> Infer the structure of JSON and paste is as types in many programming languages

![Paste JSON as Code](screenshots/paste-json-as-code.gif)

## [Path Autocomplete](https://marketplace.visualstudio.com/items?itemName=ionutvmi.path-autocomplete)

> Provides path completion for visual studio code.

![Path Autocomplete](screenshots/path-autocomplete.gif)

## [Path IntelliSense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)

> Visual Studio Code plugin that autocompletes filenames

![Autocompletion for filenames animation](screenshots/autocompletion-for-filenames-animation.gif)

## [Peacock](https://marketplace.visualstudio.com/items?itemName=johnpapa.vscode-peacock)

> Subtly change the color of your VS Code workspace — ideal for telling apart identical windows or monorepo projects.

## [Print](https://marketplace.visualstudio.com/items?itemName=pdconsec.vscode-print)

> Print converts the code being edited into an HTML file, displays it by browser and prints it.

![Print](screenshots/print.gif)

## [Project Dashboard](https://marketplace.visualstudio.com/items?itemName=kruemelkatze.vscode-dashboard)

> VSCode Project Dashboard is a Visual Studio Code extension that lets you organize your projects in a speed-dial like manner. Pin your frequently visited folders, files, and SSH remotes onto a dashboard to access them quickly.

![Project Dashboard](screenshots/project-dashboard.gif)

## [Project Manager](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager)

> Easily switch between projects.

![Switch between projects screenshot](./screenshots/project-manager.png)

## [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv)
> Highlight columns in comma, tab, semicolon and pipe separated files, consistency check and linting with CSVLint, multi-cursor column editing, column trimming and realignment, and SQL-style querying with RBQL.

![Rainbow CSV](screenshots/rainbow-csv.png)

## [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

> Allows users to open any folder in a container, on a remote machine, container or in Windows Subsystem for Linux(WSL) and take advantage of VS Code's full feature set.

![Remote SSH extension at work](screenshots/remote-ssh-extension-at-work.gif)

## [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)

> Allows you to send HTTP request and view the response in Visual Studio Code directly.

![Send HTTP request and view response animation](screenshots/send-http-request-and-view-response-animation.gif)

## [SemanticDiff](https://marketplace.visualstudio.com/items?itemName=semanticdiff.semanticdiff)

> Language-aware diffs that ignore formatting-only changes and highlight the meaningful edits.

## [SonarQube for IDE](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarlint-vscode)

> Detects bugs, code smells and security issues in real time across many languages (formerly SonarLint).

## [Text Power Tools](https://marketplace.visualstudio.com/items?itemName=qcz.text-power-tools)

> All-in-one extension for text manipulation: filtering (grep), remove lines, insert number sequences and GUIDs, format content as table, change case, converting numbers and more. Great for finding information in logs and manipulating text.

![Text Power Tools](screenshots/text-power-tools.gif)

## [Timing](https://marketplace.visualstudio.com/items?itemName=HaaLeo.timing)

> Time converter extension to convert timestamps from/to various formats and insert them on demand or just display them. It further provides a neat hover provider to beautify epoch timestamps instantly. All features are highly customizable.

![Timing](screenshots/timing.gif)

## [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)

> Custom keywords, highlighting, and colors for TODO comments. As well as a sidebar to view all your current tags.

![Todo Tree](screenshots/todo-tree.png)

## [Toggle](https://marketplace.visualstudio.com/items?itemName=rebornix.toggle)

> Toggle any VS Code setting by your favorite keybindings.

Example of toggling `typescript.inlayHints.functionLikeReturnTypes.enabled` by shortcut:

![Toggle example demo](screenshots/toggle-example.gif)

## [Toggle Quotes](https://marketplace.visualstudio.com/items?itemName=BriteSnow.vscode-toggle-quotes)

> Cycle between single, double and backtick quotes

![Toggle Quotes](screenshots/toggle-quotes.gif)

## [Trunk](https://marketplace.visualstudio.com/items?itemName=Trunk.io)

> Meta-linter and formatter that runs and manages many linters/formatters from one config, plus check, test and merge tooling.

## [twinny](https://marketplace.visualstudio.com/items?itemName=rjmacarthy.twinny)

> Local-first AI code completion, chat, inline edit and code review using models you run yourself (Ollama, LM Studio, llama.cpp or any OpenAI-compatible server) or hosted APIs. Free, MIT-licensed, no account and no telemetry.

![twinny](./screenshots/twinny.gif)

## [Typescript Destructure](https://marketplace.visualstudio.com/items?itemName=tusaeff.vscode-typescript-destructure-plugin)

> TypeScript Language Service Plugin providing a set of source actions for easy objects destructuring

![Typescript Destructure](screenshots/typescript-destructure.gif)

## [WakaTime](https://marketplace.visualstudio.com/items?itemName=WakaTime.vscode-wakatime)

> Automatic time tracker and productivity dashboard showing how long you coded in each project, file, branch, and language.

# Pair programming

## [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)

> Visual Studio Live Share enables you to collaboratively edit and debug with others in real time, regardless what programming languages you're using or app types you're building.

# Formatting & Beautification

## Auto Rename Tag

> Native settings, just add `"editor.linkedEditing": true` to your `settings.json` file

> Auto rename paired HTML/XML tags

## [Better Align](https://marketplace.visualstudio.com/items?itemName=Chouzz.vscode-better-align)

> Align your code by colon(:), assignment(=,+=,-=,*=,/=) and arrow(=>). It has additional support for comma-first coding style and trailing comment.
>
> And it doesn't require you to select what to be aligned, the extension will figure it out by itself.

![Better Align](screenshots/better-align.gif)

## [html2pug](https://marketplace.visualstudio.com/items?itemName=dbalas.vscode-html2pug)

> Transform html to pug inside your Visual Studio Code, forget about using an external page anymore.

## [Paste and Indent](https://marketplace.visualstudio.com/items?itemName=Rubymaniac.vscode-paste-and-indent)

> Paste code with "correct" indentation

![Indentation of pasted code animation](screenshots/indentation-of-pasted-code-animation.gif)

## [Sort Lines](https://marketplace.visualstudio.com/items?itemName=Tyriar.sort-lines)

> Sorts lines of text in specific order

![Sorts lines of text in specific order animation](screenshots/sorts-lines-of-text-in-specific-order-animation.gif)

## [Surround](https://marketplace.visualstudio.com/items?itemName=yatki.vscode-surround)

> A simple yet powerful extension to add wrapper templates around your code blocks.

![Wrap a template around a code block](screenshots/wrap-a-template-around-a-code-block.gif)

## [Wrap Selection](https://marketplace.visualstudio.com/items?itemName=konstantin.wrapSelection)

> Wraps selection or multiple selections with symbol or multiple symbols

![Wraps selection or multiple selections with symbol or multiple symbols animation](screenshots/wraps-selection-or-multiple-selections-with-symbol-or-multiple-symbols-animation.gif)

## [Formatting Toggle](https://marketplace.visualstudio.com/items?itemName=tombonnike.vscode-status-bar-format-toggle)

> Allows you to toggle your formatter on and off with a simple click

## [shell-format](https://marketplace.visualstudio.com/items?itemName=foxundermoon.shell-format)
> shell script & Dockerfile & dotenv format

![shell-format](screenshots/shell-format.gif)

## [Vscode Google Translate](https://marketplace.visualstudio.com/items?itemName=funkyremi.vscode-google-translate)
> Quickly translate selected text right in your code

![Vscode Google Translate](screenshots/vscode-google-translate.gif)

## Explorer Icons

### [City Lights Icons](https://marketplace.visualstudio.com/items?itemName=Yummygum.city-lights-icon-vsc)

![City Lights Icons](screenshots/city-lights-icons.gif)

### [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)

![Material Icon Theme](screenshots/material-icon-theme.png)

### [VSCode Icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

![VSCode Icons](screenshots/vscode-icons.gif)

# Uncategorized

## [AudioLens](https://marketplace.visualstudio.com/items?itemName=simzhou.audiolens)

> Inspect audio beside code and dataset manifests with waveforms, spectrograms, per-channel playback, and selection analysis. Supports raw PCM, Kaldi WAV Ark entries, and Remote SSH workspaces.

![AudioLens](./screenshots/audiolens.gif)

## [carbon-now-sh](https://marketplace.visualstudio.com/items?itemName=ericadamski.carbon-now-sh)
 > Send your code to [carbon.now.sh](https://carbon.now.sh).
 ![Send your code to carbon.now.sh animation](screenshots/send-your-code-to-carbon-now-sh-animation.gif)

## [Claude Code Manager](https://marketplace.visualstudio.com/items?itemName=vishalguptax.claude-manager)

> Manage Claude Code sessions, MCP servers, skills, slash commands, hooks, agents and accounts from a sidebar. Full-text session search with git-branch-aware resume. 100% local, zero telemetry.

![Claude Code Manager demo](./screenshots/claude-code-manager.gif)

## [CodeRoad](https://marketplace.visualstudio.com/items?itemName=CodeRoad.coderoad)

> Play interactive tutorials in your favorite editor.

![CodeRoad Demo](screenshots/coderoad-demo.gif)

## [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)

> Run code snippet or code file for multiple languages: C, C++, Java, JavaScript, PHP, Python, Perl, Ruby, Go, Lua, Groovy, PowerShell, BAT/CMD, BASH/SH, F# Script, C# Script, VBScript, TypeScript, CoffeeScript, Scala, Swift, Julia, Crystal, OCaml Script

![Run a snippet or file animation](screenshots/run-a-snippet-or-file-animation.gif)

## [Code Time](https://marketplace.visualstudio.com/items?itemName=softwaredotcom.swdc-vscode)

> Automatic time reports by project and other programming metrics right in VS Code.

## [Color Highlight](https://marketplace.visualstudio.com/items?itemName=naumovs.color-highlight)

> Highlight web colors in your editor

![Highlight web colors in your editor screenshot](screenshots/highlight-web-colors-in-your-editor-screenshot.png)

## [Dash](https://marketplace.visualstudio.com/items?itemName=deerawan.vscode-dash)

> Dash integration in Visual Studio Code

![Dash integration screenshot](screenshots/dash-integration-screenshot.png)

## [Document Viewer](https://marketplace.visualstudio.com/items?itemName=SyncfusionInc.Document-Viewer-VSCode-Extensions)

> View Word, Excel, PDF, Markdown and CSV files directly inside VS Code.

## [Editor Config for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

> Editor Config for VS Code

## [Edit with Shell Command](https://marketplace.visualstudio.com/items?itemName=ryu1kn.edit-with-shell)

> Leverage your favourite shell commands to edit text

![Edit with Shell Command](screenshots/edit-with-shell-command.gif)

## [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)

> A simple extension to make indentation more readable.

![indent-rainbow](screenshots/indent-rainbow.png)

## [Interface generator](https://marketplace.visualstudio.com/items?itemName=dotup.dotup-vscode-interface-generator)

> Quickly generate interface definitions from typescript class

![Interface generator](screenshots/interface-generator.gif)

## [iTerm2 Theme Sync](https://marketplace.visualstudio.com/items?itemName=tusaeff.vscode-iterm2-theme-sync)

> Syncs selected VSCode theme with iTerm2 color profile

![iTerm2 Theme Sync](screenshots/iterm2-theme-sync.gif)

## [JFrog](https://marketplace.visualstudio.com/items?itemName=JFrog.jfrog-vscode-extension)

> Adds JFrog Xray scanning of project dependencies to your VS Code IDE. It allows developers to view panels displaying vulnerability information about the components and their dependencies directly in their VS Code IDE. The extension also allows developers to track the status of the code while it is being built, tested and scanned on the CI server.

![JFrog](screenshots/jfrog.png)

## [Mysti](https://marketplace.visualstudio.com/items?itemName=DeepMyst.mysti)

> Multi-agent AI coding assistant for working with several coding agents in one VS Code conversation.

![Mysti](./screenshots/mysti.gif)

## [Output Colorizer](https://marketplace.visualstudio.com/items?itemName=IBM.output-colorizer)
> Syntax highlighting for the VS Code Output Panel and log files

![IBM.output-colorizer](screenshots/ibm-output-colorizer.jpg)

## [Password Generator](https://marketplace.visualstudio.com/items?itemName=ftonato.password-generator)

> Create a secure password using our generator tool. Help prevent a security threat by getting a strong password today.

![Password Generator](screenshots/password-generator.gif)

## [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)

> The official PlatformIO IDE: a cross-platform ecosystem for embedded/IoT development supporting 1000+ boards and many platforms and frameworks, with build, debug and unit testing.

## [Polacode](https://marketplace.visualstudio.com/items?itemName=pnp.polacode)

> Polaroid for your code 📸.

![Make a polaroid image of your code animation](screenshots/make-a-polaroid-image-of-your-code-animation.gif)

## [Quokka](https://marketplace.visualstudio.com/items?itemName=WallabyJs.quokka-vscode)

> Rapid prototyping playground for JavaScript and TypeScript in VS Code, with access to your project's files, inline reporting, code coverage and rich output formatting.

![Integrated JavaScript/TypeScript playground animation](screenshots/integrated-javascript-typescript-playground-animation.gif)

## [Runner](https://marketplace.visualstudio.com/items?itemName=mattn.Runner)

> Run various scripts right from VS Code

![Run various scripts right from VS Code animation](screenshots/run-various-scripts-right-from-vs-code-animation.gif)

## [SARIF Explorer](https://marketplace.visualstudio.com/items?itemName=trailofbits.sarif-explorer)

> Triage static-analysis results from SARIF files: view, group, filter and annotate findings. By Trail of Bits.

## [SFTP](https://marketplace.visualstudio.com/items?itemName=Natizyskunk.sftp)

> Sync files to a remote server over SFTP/FTP, with upload-on-save, diff and remote browsing. Maintained successor to the original liximomo SFTP extension.

## [SVG](https://marketplace.visualstudio.com/items?itemName=jock.svg)

> A Powerful SVG Language Support Extension(beta). Almost all the features you need to handle SVG.

![SVG](screenshots/svg.png)

## [Text Marker (Highlighter)](https://marketplace.visualstudio.com/items?itemName=ryu1kn.text-marker)

> Highlight multiple text patterns with different colors at the same time. Highlighting a single text pattern can be done with the editor's search functionality, but it cannot highlight multiple patterns at the same time, and this is where this extension comes handy.

![Text Marker (Highlighter)](screenshots/text-marker-highlighter.gif)

# Themes

## Syntax

### [2077 theme by Endormi](https://marketplace.visualstudio.com/items?itemName=Endormi.2077-theme)

Cyberpunk 2077 inspired theme

<a href="https://marketplace.visualstudio.com/items?itemName=Endormi.2077-theme">
  <img src="./themes/screenshots/endormi.2077-theme.png" width="600" />
</a>

### [An Old Hope Theme by Dustin Sanders](https://vscodethemes.com/e/dustinsanders.an-old-hope-theme-vscode)

VSCode theme inspired by a galaxy far far away...

<a href="https://vscodethemes.com/e/dustinsanders.an-old-hope-theme-vscode">
  <img src="./themes/screenshots/dustinsanders.an-old-hope-theme-vscode.png" width="600" />
</a>

### [Ariake Dark by wart](https://vscodethemes.com/e/wart.ariake-dark)

Dark VSCode theme inspired by Japanese traditional colors and the poetry composed 1000 years ago.

<a href="https://vscodethemes.com/e/wart.ariake-dark">
  <img src="./themes/screenshots/wart.ariake-dark.png" width="600" />
</a>

### [Atomize by emroussel](https://vscodethemes.com/e/emroussel.atomize-atom-one-dark-theme)

A detailed and accurate Atom One Dark Theme.

<a href="https://vscodethemes.com/e/emroussel.atomize-atom-one-dark-theme">
  <img src="./themes/screenshots/atomize.png" width="600" />
</a>

### [Atom One Dark Theme by Mahmoud Ali](https://vscodethemes.com/e/akamud.vscode-theme-onedark)

One Dark Theme based on Atom.

<a href="https://vscodethemes.com/e/akamud.vscode-theme-onedark">
  <img src="./themes/screenshots/akamud.vscode-theme-onedark.png" width="600" />
</a>

### [Ayu by teabyii](https://vscodethemes.com/e/teabyii.ayu)

A simple theme with bright colors and comes in three versions — dark, light and mirage for all day long comfortable work.

<a href="https://vscodethemes.com/e/teabyii.ayu">
  <img src="./themes/screenshots/teabyii.ayu.png" width="600" />
</a>

### [Captain Sweetheart by ultradracula](https://vscodethemes.com/e/ultradracula.captain-sweetheart)

Tuff but sweet theme.

<a href="https://vscodethemes.com/e/ultradracula.captain-sweetheart">
  <img src="./themes/screenshots/ultradracula.captain-sweetheart.png" width="600" />
</a>

### [City Lights by Yummygum](https://vscodethemes.com/e/Yummygum.city-lights-theme)

🏙 Yummygum's Official City Lights suite

<a href="http://citylights.xyz">
  <img src="./themes/screenshots/city-lights-yummygum.png" width="600" />
</a>

### [Cobalt2 Theme Official by Wes Bos](https://vscodethemes.com/e/wesbos.theme-cobalt2)

🔥 Official theme by Wes Bos.

<a href="https://vscodethemes.com/e/wesbos.theme-cobalt2">
  <img src="./themes/screenshots/wesbos.theme-cobalt2.png" width="600" />
</a>

### [Dracula Official by Dracula Theme](https://vscodethemes.com/e/dracula-theme.theme-dracula)

Official Dracula Theme. A dark theme for many editors, shells, and more.

<a href="https://vscodethemes.com/e/dracula-theme.theme-dracula">
  <img src="./themes/screenshots/dracula-theme.theme-dracula.png" width="600" />
</a>

### [Edge by Bogdan Lazar](https://vscodethemes.com/e/bogdanlazar.edge)

A simple theme with bright colors in three variants — Night Sky, Serene and Ocean for all day long comfortable work.

<a href="https://vscodethemes.com/e/bogdanlazar.edge">
  <img src="./themes/screenshots/bogdanlazar.edge-theme.png" width="600" />
</a>

### [Eva Theme by fisheva](https://vscodethemes.com/e/fisheva.eva-theme)

A colorful and semantic coloring code theme.

<a href="https://vscodethemes.com/e/fisheva.eva-theme">
  <img src="./themes/screenshots/fisheva.eva-theme.png" width="600" />
</a>

### [Fairy Floss by nopjmp and sailorhg](https://vscodethemes.com/e/nopjmp.fairyfloss)

A fun, purple-based pastel/candy/daydream fairyfloss theme made by sailorhg.

<a href="https://vscodethemes.com/e/nopjmp.fairyfloss">
  <img src="./themes/screenshots/nopjmp.fairyfloss.png" width="600" />
</a>

### [GitHub Theme by GitHub](https://vscodethemes.com/e/GitHub.github-vscode-theme)

GitHub theme for VS Code.

<a href="https://vscodethemes.com/e/GitHub.github-vscode-theme">
  <img src="./themes/screenshots/github.github-vscode-theme.png" width="600" />
</a>

### [GitHub Theme by Thomas Pink](https://vscodethemes.com/e/thomaspink.theme-github)

GitHub Theme for Visual Studio Code.

<a href="https://vscodethemes.com/e/thomaspink.theme-github">
  <img src="./themes/screenshots/thomaspink.theme-github.png" width="600" />
</a>

### [Jellybeans Theme by Dimitar Nonov](https://vscodethemes.com/e/DimitarNonov.jellybeans-theme)

Jellybeans Theme for Visual Studio Code.

<a href="https://vscodethemes.com/e/DimitarNonov.jellybeans-theme">
  <img src="./themes/screenshots/jellybeans-theme.png" width="600" />
</a>

### [Material Palenight Theme by whizkydee](https://vscodethemes.com/e/whizkydee.material-palenight-theme)

An elegant and juicy material-like theme for Visual Studio Code.

<a href="https://vscodethemes.com/e/whizkydee.material-palenight-theme">
  <img src="./themes/screenshots/whizkydee.material-palenight-theme.png" width="600" />
</a>

### [Monokai Pro by monokai (commercial)](https://vscodethemes.com/e/monokai.theme-monokai-pro-vscode)

Beautiful functionality for professional developers, from the author of the original Monokai color scheme.

<a href="https://vscodethemes.com/e/monokai.theme-monokai-pro-vscode">
  <img src="./themes/screenshots/1079cc76.png" width="600" />
</a>

### [Night Owl by Sarah Drasner](https://vscodethemes.com/e/sdras.night-owl)

A VS Code theme for the night owls out there. Works well in the daytime, too, but this theme is fine-tuned for those of us who like to code late into the night. Color choices have taken into consideration what is accessible to people with color blindness and in low-light circumstances. Decisions were also based on meaningful contrast for reading comprehension and for optimal razzle dazzle. ✨

<a href="https://marketplace.visualstudio.com/items?itemName=sdras.night-owl">
  <img src="./themes/screenshots/night-owl.png" width="600" />
</a>

### [Niketa Theme by Dejan Toteff](https://marketplace.visualstudio.com/items?itemName=selfrefactor.Niketa-theme)

Collection of 18 light themes separated in 4 groups by background's brightness.

<a href="https://marketplace.visualstudio.com/items?itemName=selfrefactor.Niketa-theme">
  <img src="./themes/screenshots/niketa-theme.png" width="600" />
</a>

### [Nord by arcticicestudio](https://vscodethemes.com/e/arcticicestudio.nord-visual-studio-code)

An arctic, north-bluish clean and elegant Visual Studio Code theme.

<a href="https://vscodethemes.com/e/arcticicestudio.nord-visual-studio-code">
  <img src="./themes/screenshots/arcticicestudio.nord-visual-studio-code.png" width="600" />
</a>

### [Omni by Rocketseat](https://vscodethemes.com/e/rocketseat.theme-omni)

A dark theme with vibrant colors by Rocketseat.

<a href="https://marketplace.visualstudio.com/items?itemName=rocketseat.theme-omni">
  <img src="./themes/screenshots/omni-by-rocketseat.png" width="600" />
</a>

### [One Dark Pro by Binaryify](https://vscodethemes.com/e/zhuangtongfa.Material-theme/one-dark-pro)

Atom's iconic One Dark theme for Visual Studio Code.

<a href="https://vscodethemes.com/e/zhuangtongfa.Material-theme/one-dark-pro">
  <img src="./themes/screenshots/zhuangtongfa.Material-theme.png" width="600" />
</a>

### [One Monokai by azemoh](https://vscodethemes.com/e/azemoh.one-monokai)

A popular free Monokai theme for Visual Studio Code, blending Monokai with Atom's One Dark.

<a href="https://marketplace.visualstudio.com/items?itemName=azemoh.one-monokai">
  <img src="./themes/screenshots/azemoh.one-monokai.png" width="600" />
</a>

### [Plastic by Will Stone](https://vscodethemes.com/e/will-stone.plastic)

A simple theme.

<a href="https://vscodethemes.com/e/will-stone.plastic">
  <img src="./themes/screenshots/will-stone.plastic.png" width="600" />
</a>

### [Rainglow by Dayle Rees](https://vscodethemes.com/e/daylerees.rainglow)

Collection of 320+ beautiful syntax and UI themes.

<a href="https://vscodethemes.com/e/daylerees.rainglow">
  <img src="./themes/screenshots/rainglow-by-dayle-rees.png" width="600" />
</a>

### [Relaxed Theme by Michael Kühnel](https://vscodethemes.com/e/mischah.relaxed-theme)

A relaxed theme to take a more relaxed view of things.

<a href="https://vscodethemes.com/e/mischah.relaxed-theme">
  <img src="./themes/screenshots/relaxed-theme.png" width="600" />
</a>

### [Shades of Purple by Ahmad Awais](https://vscodethemes.com/e/ahmadawais.shades-of-purple)

⚡ A professional theme with hand-picked & bold shades of purple 💜 to go along with your VS Code. A custom VS Code theme with style.

<a href="https://vscodethemes.com/e/ahmadawais.shades-of-purple">
  <img src="./themes/screenshots/ahmadawais.shades-of-purple.png" width="600" />
</a>

### [Slime Theme by smlombardi](https://vscodethemes.com/e/smlombardi.slime)

A dark syntax/workbench theme for Visual Studio Code - optimized for SCSS, HTML, JS, TS, Markdown, and PHP files.

<a href="https://vscodethemes.com/e/smlombardi.slime">
  <img src="./themes/screenshots/slime.png" width="600" />
</a>

### [Vira Theme by Vira](https://vscodethemes.com/e/vira.vsc-vira-theme)

Official successor to Material Theme, with a set of dark themes designed to reduce visual noise in long coding sessions.

<a href="https://vscodethemes.com/e/vira.vsc-vira-theme">
  <img src="./themes/screenshots/vira.vsc-vira-theme.png" width="600" />
</a>

# People to Follow

A list of Twitter accounts for various people in the VS Code Community

- [@code](https://twitter.com/code) - The official VS Code Twitter
- [@auchenberg](https://twitter.com/auchenberg) - VS Code Program Manager
- [@BenjaminPasero](https://twitter.com/BenjaminPasero) - VS Code Dev
- [@chrisdias](https://twitter.com/chrisdias) - VS Code Program Manager
- [@_clarkio](https://twitter.com/_clarkio) - Developer Advocate @ Azure. Creator of VS Code release highlight videos
- [@eamodio](https://twitter.com/eamodio) - GitLens creator
- [@ErichGamma](https://twitter.com/ErichGamma) - VS Code Dev
- [@IsidorN](https://twitter.com/IsidorN) - VS Code Dev
- [@joaomoreno](https://twitter.com/joaomoreno) - VS Code Dev
- [@lannonbr](https://twitter.com/lannonbr) - Creator of vscode.rocks & JS Parameter Annotations extension
- [@maeschli](https://twitter.com/maeschli) - VS Code Dev
- [@mattbierner](https://twitter.com/mattbierner) - VS Code Dev
- [@MrAhmadAwais](https://twitter.com/MrAhmadAwais) - JS/WordPress Core Dev. Creator of VSCode.pro course & Shades of Purple theme
- [@ramyanexus](https://twitter.com/ramyanexus) - VS Code Dev. Maintainer of Go extension
- [@Tyriar](https://twitter.com/Tyriar) - VS Code Dev. Creator of xterm.js

# Resources for extension developers

## Documentation

- [Visual Studio Code API](https://code.visualstudio.com/api) section of [Official Documentation](https://code.visualstudio.com/docs)

## Libraries

- [typed-vscode](https://www.npmjs.com/package/typed-vscode) - Generates types from contribution points of your extension manifest

## Tools

- [Online TextMate Themes Editor](https://el-angel.github.io/theme-editor/) - since VS Code supports TextMate themes, you can create them in this online editor and then create a new VS Code package using [Yo Code](https://code.visualstudio.com/docs/extensions/yocode) tool
- [Yo Code - Extension Generator](https://code.visualstudio.com/docs/extensions/yocode)
- [Open in Code](https://github.com/sozercan/OpenInCode) - macOS Finder toolbar app to open current folder in Visual Studio Code

![macOS Finder toolbar app to open current folder in Visual Studio Code animation](screenshots/macos-finder-toolbar-app-to-open-current-folder-in-visual-studio-code-animation.gif)

- [Themer](https://themer.dev) - Easily create your own theme for VS Code (and matching ones for your other tools).
- [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack) - Microsoft's official Azure extension pack, bundling the core Azure extensions for working with Azure resources directly from VS Code.

# Online Courses

## Visual Studio Code Power User Course (commercial)

After 10 years with Sublime Text, [Ahmad Awais](https://twitter.com/MrAhmadAwais/) switched to VSCode, built [Shades of Purple theme](https://marketplace.visualstudio.com/items?itemName=ahmadawais.shades-of-purple), and spent over a 1,000 hours perfecting his setup. He has launched a VSCode Power User Course to help you switch today. You can bring all your custom settings from the previous editor and learn the power user workflows for HTML/CSS, Git/GitHub & Open Source, supercharged Markdown, and everything from JavaScript to PHP, Go, Python, C++, C#, ROR. In this course, you'll also learn to install/setup 50+ Extensions.

- [VSCode.pro](https://vscode.pro/) - 📺 Huge five hours 65 videos VSCode course.
- [Ahmad Awais](https://twitter.com/MrAhmadAwais/) - 🙌 Creator of Shades of Purple theme. Core Developer for WP/JS. OSS Dev Advocate.

# Contribute

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

# License

I am providing code and resources in this repository to you under an open source license. Because this is my personal repository, the license you receive to my code and resources is from me and not my employer (Microsoft).

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Valerii Iatsko](https://viatsko.me) has waived all copyright and related or neighboring rights to this work.
