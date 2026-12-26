# My Path in Computer Science

Explore six specializations in Informatics with Biomedical Applications. Select from 59 courses across semesters 5–8 and see how much of each specialization your choices cover.

## Quick start

1. Open [informatics-formatted.html](./informatics-formatted.html) in a modern browser. The file contains the HTML, CSS, JavaScript, and course data. No package installation is required.
2. Select **EN** in the top bar to switch to English.
3. Click **Sample selection**. You should see six selected courses and **38%** coverage for **Data & AI**.
4. Click **Clear** to start choosing your own courses.

If your browser restricts local files, open a terminal in the folder containing the HTML file and run this command with Python 3.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

[Open the app locally](http://127.0.0.1:8000/informatics-formatted.html). Press `Ctrl+C` in the terminal to stop the server.

## Controls

| Action | Result |
| --- | --- |
| Select or deselect a course | Updates the counts and percentages for every related specialization. |
| Click a wheel segment or specialization name | Shows a suggested career role and the selected courses in that field. Click again to close the details. |
| Drag horizontally or vertically on the wheel | Rotates the wheel or changes the camera angle. |
| Double-click the wheel | Resets the camera angle. |
| Use the language and theme switches | Switches between Greek and English or light and dark mode. |

Press `Tab` until the wheel has keyboard focus. Use `←` and `→` to move between specializations and `↑` and `↓` to adjust the camera angle. When no specialization is open, `Enter` opens the leading one. Press `Esc` to close the details while keeping your course selections.

The app saves language and theme preferences in `localStorage` when available. Reloading the page clears your course selections.

## How the percentages work

Coverage is the number of selected courses in a specialization divided by the total number of courses in that specialization. The app rounds the result to the nearest whole percent. For example, the sample covers 6 of 16 Data & AI courses, so 37.5% appears as **38%**.

A course can count toward several specializations. For example, Artificial Intelligence contributes to B, C, and E. This means the percentages can add up to more than 100%.

To choose the specialization shown under **you lean towards**, `update()` adds 0.001 per selected course in that field to its coverage fraction. This small adjustment can change the ranking when scores are close. It leaves the displayed percentages unchanged.

The career roles are illustrative. Consult the department’s study guide for official specialization requirements.

## Edit courses and specializations

Open the HTML file in a code editor and search for `const S`. Each semester maps Greek course titles to one or more specialization codes.

| Code | Specialization |
| --- | --- |
| A | Software and Information Systems |
| B | Data Science and Artificial Intelligence |
| C | Intelligent Systems and Robotics |
| D | Network-Centric Systems and Communications |
| E | Computational Biology and Bioinformatics |
| F | Theoretical Computer Science and Computational Mathematics |

To add a course that counts toward A and B, insert an entry like this in the relevant semester in `S`.

```js
"Τίτλος νέου μαθήματος": "AB",
```

Add the same Greek title to `COURSE_EN` with its English translation.

```js
"Τίτλος νέου μαθήματος": "New Course Title",
```

Use a unique Greek title across all semesters because the app uses it as the course identifier. If you rename a course used in the sample, update the list in `$("demo").onclick` as well.

| Code location | What to edit |
| --- | --- |
| `D` | Specialization codes, full and short names, career roles, and colors |
| `T` | Greek and English interface text |
| `build3D()` | The 3D scene, camera, and wheel animation |

After editing, reload the page. Check that the new course appears in both languages and that selecting it updates the correct specializations.

## If the 3D wheel does not appear

The wheel requires WebGL and access to jsDelivr to load Three.js 0.160.0. The Inter font also loads from jsDelivr. If Three.js fails to load or WebGL is unavailable, you can still select courses and click a specialization button to see its coverage.
