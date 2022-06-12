# Weekly Nerd 3

# Atomic Design

Recently, I visited De Voorhoede where they gave us a presentation about the company. They explained how they used Atomic Design, and afterwards we did an assignment where we had to cut out pieces of a website and divide them into categories used in atomic design.

## How atomic design works

Atomic design is built up in a hierarchy, this hierarchy consists of 5 stages: atoms, molecules, organisms, templates and pages.
Atomic design is based on chemistry, like when you combine atoms you get a molecule.

![atomic-design-abstract-concrete](https://user-images.githubusercontent.com/24413936/173233606-90339e70-2edd-4867-9f60-bb1973bf1dd9.png)

### Atoms

The atoms are the foundation of the page. The atoms consist of basic HTML elements like form labels, inputs and buttons. Atoms are the smallest items on the page and can't be broken down further.

### Molecules

Molecules are groups of atoms. In interfaces, molecules are groups of atoms, so on a website it would be a search form consisting of a label, input and button, the label, input and button are all atoms, and together they create the search form molecule. When you combine loose atoms in molecules, they have a function.

### Organisms

Organisms are more complex UI components which exist of groups of molecules, which exists of atoms. If a header is an organism, then it consists of a search molecule, a navigation molecule and a logo which is an atom.

While organisms can consist of different molecules, there are also organisms which have the same molecule that keeps getting repeated. Like a website of an online store which has all its products as molecules repeated over the page. This organism is usually displayed in some kind of grid.

### Templates

Now all the atoms, molecules and organisms are combined into a template. Templates are page-level objects which have all the components into a layout with content and structure. It's important to show all the components together, so you can see how it would function as a whole. Templates focus on the page's structure rather than it's content.

### Pages

At last, you have the pages, these pages consist of the templates with the user interface. On the pages you can see the real content and where it will be placed. On pages, the placeholder content is replaced with real content. The page state is the last state your design will go through, and it's clear what the whole page will look like.

![instagram-atomic](https://user-images.githubusercontent.com/24413936/173233612-e3e3dda8-0a13-484c-8a3c-ab06261370f2.png)

## Why choose atomic design

It may seem like a lot of work to put into the website while designing the pages. By using atomic design, it helps you create more effective, deliberated UI design systems.

## Source

Frost, B. (n.d.). Atomic Design Methodology | Atomic Design by Brad Frost. Atomic Design by Brad Frost. Retrieved June 10, 2022, from https://atomicdesign.bradfrost.com/chapter-2/
