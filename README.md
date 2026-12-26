# CRESCENT Community Fault Model Book

[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)

Documentation for the CRESCENT Community Fault Model (CFM) and its web viewer.

**Read the book:** https://cascadiaquakes.github.io/cfm-book/

**Viewer:** https://cfm.cascadiaquakes.org

---

## Contents

- **CFM Model Viewer**: about the viewer and its contacts
- **User Guide**: how to use the 2D and 3D fault viewers
- **Inclusion Criteria**: how faults are selected for the model
- **Model Data**: downloads and citation for the fault model
- **Tools**: fault geometry tools that work with the CFM

---

## Building Locally

The book is built with [MyST](https://mystmd.org). With Node.js installed, run from the repository root:

```bash
npx --yes mystmd start
```

Then open the URL it prints.

---

## Deployment

GitHub Actions builds the book on every push to `main` and publishes it to GitHub Pages.

---

## License

This project is licensed under the BSD 3-Clause License. See [LICENSE](LICENSE).

---

## Contacts

- **Amanda M. Thomas**, University of California, Davis: [amthom@ucdavis.edu](mailto:amthom@ucdavis.edu)
- **Rebecca Fildes**, Western Washington University and University of California, Davis: [fildesr@wwu.edu](mailto:fildesr@wwu.edu)
- **William Marfo**, University of California, Davis: [wmarfo@ucdavis.edu](mailto:wmarfo@ucdavis.edu)
- **Loïc Bachelot**, University of Oregon: [lbachelo@uoregon.edu](mailto:lbachelo@uoregon.edu)

For corrections or suggestions, please [open an issue](https://github.com/cascadiaquakes/cfm-book/issues).

---

## Acknowledgments

<table>
  <tr>
    <td align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/cascadiaquakes/.github/main/assets/crescent-circle.png" alt="CRESCENT Logo" width="150" />
    </td>
    <td align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/cascadiaquakes/.github/main/assets/nsf-logo.png" alt="NSF Logo" width="450" />
    </td>
  </tr>
</table>

This project is supported by the National Science Foundation through the Cascadia Region Earthquake Science Center (CRESCENT), Cooperative Agreement EAR-2225286.
