# Plan

format: plan-tree 1

## Goals

### G0 upkeep

Work that no goal planned: problems, checks and small additions.

- done: 1 since 2026-12-08, closed G0T2 and G0T45 to G0T55, of them dropped G0T45 to G0T55

- G0T1 publish 0.4.0 and tag it
  - status: proposed, waits for the user to publish
  - priority: 1
  - needs: G0T57
  - check: `git ls-remote --exit-code origin refs/tags/v0.4.0`
  - note: was the next step in Current state. The user publishes, never Claude (the command is in CLAUDE.md, Commands), then `v0.4.0` is tagged on the commit that G0T57 builds from. 0.4.0 carries `default-nodes` (a script that lists `PlotNode` now fails) and `input-nodes`. The user decided on 2026-12-08 to build 0.4.0 again first (G0T57).
- G0T3 clear the security advisory on virtualenv
  - status: proposed
  - priority: 2
  - check: `python3 -c "import re; t = open('uv.lock').read(); v = re.search(r'name = .virtualenv.\nversion = .([0-9.]+)', t)[1]; assert tuple(map(int, v.split('.'))) >= (21, 14, 13), v"`
  - files: uv.lock
  - note: was a known problem (audit of 2026-10-24). `uv.lock` holds virtualenv 21.14.11, which has GHSA-cx6f-vjhg-g3cc (CVSS 7.1, fixed in 21.14.13). It is a tool that pre-commit needs, not part of the library. `uv lock --upgrade-package virtualenv` clears it. The user decides.
- G0T4 let a bool output feed the four logical ufunc nodes
  - status: approved
  - priority: 2
  - check: `uv run --locked pytest --no-cov -q tests/test_wrap_ufuncs.py -k isnan_feeds_logical_not`
  - files: src/element_51/wrap.py, docs/wrapping.md
  - note: was a known problem. `logical_and`, `logical_or`, `logical_xor` and `logical_not` take floats, because the scan takes the first all-float64 loop, and a bool output cannot link to a float input (only int to float links), so `isnan` into `logical_not` cannot be wired. The user decided on 2026-12-08 that the four take bool inputs. Links that feed numbers into them must then be redrawn by hand.
- G0T5 show NaN and infinity on a card
  - status: approved
  - priority: 2
  - check: `uv run --locked pytest --no-cov -q tests/test_protocol.py -k nan_outcome`
  - note: was a known problem. A node that returns NaN or infinity as a float is sent as JSON `null` (the default of pydantic), so the browser would show `null`. Checked on 2026-10-19 with a `NodeOutcome` record, not handled. The user decided on 2026-12-08 that NaN shows as `nan`.
- G0T6 stop a browser edit and a script edit from taking the same node id
  - status: approved
  - priority: 2
  - check: `uv run --locked pytest --no-cov -q tests/test_session.py -k same_node_id`
  - note: was a known problem. The browser picks ids from its own copy. Python refuses the later edit, and the browser may or may not show the reason, depending on whether the snapshot that makes the edit moot arrives first.
- G0T7 let a text input be set to the empty string
  - status: approved
  - priority: 2
  - check: `uv run --locked python tools/run_browser_tests.py --only uiKeysEmptyText`
  - note: was a known problem. An empty input box means "use the default". The walk-through in the check does not exist yet.
- G0T8 add a script call that sets a value and updates open pages
  - status: proposed
  - priority: 3
  - check: `uv run --locked pytest --no-cov -q tests/test_session.py -k set_value_pushes`
  - note: was a known problem. `app.apply` with `SetValue` works, but it does not push to open pages.
- G0T9 try the wrapped numpy and own-module examples
  - status: waiting
  - priority: 3
  - check: user. Run `uv run examples/h_wrapping/h1_numpy_ufuncs.py` (right-click, the `Numpy` flyout, Run) and `uv run examples/h_wrapping/h2_own_module.py`, and read `docs/wrapping.md`, which is Claude's draft.
  - note: was in Current state, for the goal `wrap-module`. Run `uv run python tools/build_wasm.py` first if needed.
- G0T10 try the slider example
  - status: waiting
  - priority: 3
  - check: user. Run `uv run examples/d_editor/d9_slider.py`.
  - note: was in Current state, for the goal `input-nodes`.
- G0T11 try the editor without the default nodes
  - status: waiting
  - priority: 3
  - check: user. Set `DEFAULTS = False` in `examples/d_editor/d8_default_nodes.py` and run it. The menu holds no default nodes.
  - note: was in Current state, for the goal `default-nodes`. The user tried the other half on 2026-10-24 and said it looks good.
- G0T12 look at the page's look and the palette box
  - status: waiting
  - priority: 3
  - check: user. Run `uv run python examples/e_look/e3_palette.py`, press the menu button at the top right, choose Load palette from Coolors link and paste `https://coolors.co/acadbc-9b9ece-6665dd-473bf0-000500`.
  - note: was in Current state, for the goals `ui-design-pass` and `palette-try`.
- G0T13 try the editor with a screen reader
  - status: waiting
  - priority: 3
  - check: user. Turn VoiceOver on with Cmd+F5, press Tab until the graph has the focus, then use the arrow keys. The longer steps are in DESIGN.md (Results, task 33).
  - note: was in Current state and Known problems. No real screen reader was tried on anything: the canvas, the page parts, the source panel, the chart label, the series colour box, the job rows, the `Run automatically` box.
- G0T14 look at the README's header on GitHub
  - status: proposed
  - priority: 3
  - check: user. The top of https://github.com/Jacopo-DM/element-51 shows the logo, the name, the badges and the GIF as you want them.
  - note: was a known problem. The header changed on 2026-10-25 (`b10bd31`, `4749ffa`, `8c17d2a`), and how GitHub shows it was not looked at.
- G0T15 run the three Python skills on this repo
  - status: proposed
  - priority: 3
  - check: user. `/zz-2-00-compliance`, `/zz-2-01-docs` and `/zz-2-02-notebooks` ran here and left nothing open.
  - note: was a known problem (audit of 2026-10-24), under their old names `/py-01-compliance`, `/py-02-docs` and `/py-03-notebooks`. Their standard was newer than their last run here. Only the user starts them.
- G0T16 take the repeated publish rule out of CLAUDE.md
  - status: proposed
  - priority: 3
  - check: `! grep -q '^- Never publish to PyPI' CLAUDE.md`
  - files: CLAUDE.md
  - note: was a known problem (audit of 2026-10-24, project-setup item 1). The line repeats the global rule. The fact that the name is registered on both sites has to stay somewhere.
- G0T17 run the three checks that the audit left out
  - status: proposed
  - priority: 3
  - check: user. The README example, `uv build` in a fresh clone and the local docs build were run, and the result was shown to you.
  - note: was a known problem (audit of 2026-10-24). The README example starts a server, and `uv build` in a fresh clone needs the WASM build.
- G0T18 export the graph as Python code
  - status: proposed
  - priority: 3
  - check: user. Build a graph in the browser, export it, and run the exported script. It gives the same result.
  - note: was a Tier 3 item, "a possible future feature (the user wants it on the list, 2026-10-22)".
- G0T19 support touch screens
  - status: proposed
  - priority: 3
  - check: user. On a touch screen, move a node, link two, resize a card and change the colour of a line.
  - note: was a Tier 3 item, "a possible future feature (the user wants it on the list, 2026-10-22)". Never tried on touch: the resize grip (14 graph units square), the colour box, the job rows, the source panel, the growing Plot card, the chart, the `Run automatically` box.
- G0T20 rename a node
  - status: proposed
  - priority: 3
  - check: user. Rename a node, save, load. The name is still there.
  - note: was left out of `card-polish` on purpose, "for after the experiment goals", which are done. It needs a display-name field in the saved file, and is useful when many nodes share a type.
- G0T21 select and move several nodes at once
  - status: proposed
  - priority: 3
  - check: user. Select two nodes and drag them together.
  - note: was a Tier 3 item of `canvas-accessibility`. No multi-select exists, so it is new behaviour.
- G0T22 show a long output value in full
  - status: proposed
  - priority: 3
  - check: user. Point at a value that a node cuts off. The whole value appears.
  - note: was a known problem. A long value ends in an ellipsis, and the full value is only available from `app.run()`.
- G0T23 show more than the first picture of a node
  - status: proposed
  - priority: 3
  - check: user. A node with two picture outputs shows both on its card.
  - note: was a known problem. A card shows the picture that is first in port name order.
- G0T24 place a new node beside the last one
  - status: proposed
  - priority: 3
  - check: user. In the host examples `f1` and `f2`, add two nodes. They do not overlap.
  - files: examples/f_embedding/
  - note: was a known problem. The examples `f1` and `f2` use an x step of 40 graph units, so a new node lands mostly on top of the last one.
- G0T25 draw a slider value that is not on the slider's grid
  - status: proposed
  - priority: 3
  - check: user. Set a slider from -10 to 10 to 0.05. The handle stands where 0.05 is, and the arrow keys still move it.
  - files: rust/element-51-core/src/fields.rs, rust/element-51-web/src/slider_ui.rs
  - note: was a known problem, found by the review of `input-nodes` on 2026-10-24. The handle snaps to `minimum` plus whole steps of a hundredth of the range, so 0.05 is drawn at 0.0 while Python and the hidden tree say 0.05. A drag always gives a grid value, and `step="any"` would lose the keyboard step. A value outside the range is drawn at the end while the card reports the error, on purpose.
- G0T26 hide the wire of a card that another card covers
  - status: proposed
  - priority: 3
  - check: user. Put Train under Plot. Its wire does not show across Plot.
  - files: rust/element-51-web/src/draw.rs
  - note: was a known problem, seen on 2026-10-22. The see-through wires are clipped to every visible card. The port squares and value boxes of a covered card are hidden since the overlap fix, and out of the Tab order, while the hidden tree keeps the field for a screen reader. The wire was left, because it is the link itself.
- G0T27 draw a job's bar well at a very small fraction
  - status: proposed
  - priority: 3
  - check: user. At step 1 of 40 the bar looks like a bar, not a small diamond.
  - note: was a known problem. The rounded rectangle is narrower than its corners.
- G0T28 keep the hidden tree's chart label current during a job
  - status: proposed
  - priority: 3
  - check: `uv run --locked python tools/run_browser_tests.py --only uiKeysJobLabel`
  - note: was a known problem. The label shows the line as it stood at the last state change, not at the last report, because the tree is rebuilt on a state change only. The walk-through in the check does not exist yet.
- G0T29 redraw only the pictures that a job update changed
  - status: proposed
  - priority: 3
  - check: user. With many picture cards, a job update redraws only the changed ones.
  - files: rust/element-51-web/src/messages.rs
  - note: was a known problem. Each job update rebuilds every picture canvas (`Pictures::from_result` in `on_job_update`), which is wasted work with many picture cards.
- G0T30 give an empty output box another word than its port
  - status: proposed
  - priority: 3
  - check: user. The empty output box of a node does not repeat the port's name.
  - note: was a known problem. The box says `output`, the same word as the port name.
- G0T31 show the hover text of a series or picture box without a mouse
  - status: proposed
  - priority: 3
  - check: user. Reach the box by keyboard. Its hover text appears.
  - files: rust/element-51-web/src/fields_ui.rs
  - note: was a known problem. The text is the canvas's `title`, set on mouse move (`tip_at`), so touch and keyboard do not get it. The hidden tree and the status line keep the word `last`.
- G0T32 let a theme colour the unticked checkbox
  - status: proposed
  - priority: 3
  - check: user. In a dark theme the unticked box of a bool input is not white.
  - note: was a known problem. A bool input is the browser's own checkbox, and a theme can tint it only when ticked (`accent`).
- G0T33 find why a redraw takes 1.5 ms instead of 0.21
  - status: proposed
  - priority: 3
  - check: user. The cause is named in DESIGN.md, with numbers.
  - cost: timing runs, which need a quiet Mac
  - note: was a known problem. At 200 nodes `tools/bench_page.js` gives 1.3 to 1.6 ms per wheel event, and 0.21 to 0.22 was recorded on 2026-10-20. It is not task 34 or the accessibility work. The last full measurement (2026-10-22, after the colour boxes and the overlap fix) was a median of 1.49, range 0.99 to 2.66. With 12 picture cards it was 2.3 to 2.8 ms, over the budget of 1.0, and is about 1.0 since `speed-up-frame`. A card costs about 0.15 ms, and drawing the pictures adds nothing measurable. A 100,000-point chart costs about 1.6 ms a frame. Not measured: the hover text lookup and the grip strokes (1.52 to 1.67 ms before the grip), and a page with job rows.
- G0T34 run the accessibility scan on what it has not seen
  - status: proposed, waits for approval of the axe-core download
  - priority: 3
  - check: user. axe-core reports 0 violations in all three themes, and you saw the list.
  - note: was in several "not checked" lists. Not scanned: tasks 28 to 33 of `canvas-accessibility` in the other two themes, `auto-run`, `plot-polish`, the colour box and Save as CSV. `purple-synthwave` was not scanned when it was added. The scan needs a download of `axe.min.js` (CLAUDE.md, Accessibility scan).
- G0T35 look at the page in a narrow window
  - status: proposed
  - priority: 3
  - check: user. In a narrow window, the source panel, the growing Plot card, the chart, the job rows and the `Run automatically` box are usable.
  - note: was in several "not checked" lists.
- G0T36 look at the dark theme, the palettes and a chart of many lines
  - status: proposed
  - priority: 3
  - check: user. In `antimony` and with a pasted palette, look at the pictures and charts, one of them with more than three lines.
  - note: was a known problem. On 2026-10-22 the light theme and `purple-synthwave` were looked at and read clearly. The contrast of every colour pair is tested for every theme and pasted palette (`tests/theme.rs`), but what the canvas draws is not: the page gives a script no card positions, so a pixel test would need a debug hook in the shipped code.
- G0T37 open a saved PNG in Word and LaTeX
  - status: proposed
  - priority: 3
  - check: user. A picture that Save as PNG made looks right in a Word and a LaTeX document.
  - note: was a known problem. The files were checked as files and by tests (2100 by 1400, 300 dpi, white, the darkened colours).
- G0T38 pick a colour in the browser's own colour dialog
  - status: waiting
  - priority: 3
  - check: user. In `uv run examples/d_editor/d7_series_colours.py`, click a colour box, choose a colour in the dialog. The line takes it.
  - note: was a known problem. The browser pane cannot open the dialog, which differs by browser, so the pick was checked by setting the value. The colour boxes make the value boxes of a chart card 34 units narrower. The user tried this example on 2026-10-22 and said it is fine, so this may be done.
- G0T39 check isolated jobs beyond the Mac
  - status: proposed
  - priority: 3
  - check: user. An isolated job starts and stops on Linux and Windows, with pictures at a high rate and with many jobs at once.
  - note: was a known problem. They were checked on macOS only. A script without the `if __name__ == "__main__":` guard, which starts the server twice, was not tried either (the docs say to use the guard). Limits: a killed job gets no `Stopped`, so it cannot clean up after itself. It is killed 0.5 s after Stop, whether or not it was about to report. A start takes a fraction of a second more, because the child imports the node's module.
- G0T40 check jobs that show pictures and many jobs at once
  - status: proposed
  - priority: 3
  - check: user. A job with a picture output on its card and several jobs that report at once behave well.
  - note: was a known problem. Job updates were checked in the browser pane only, without these two cases.
- G0T41 clear the three type notes in the notebooks
  - status: proposed
  - priority: 3
  - check: `uv run --locked ty check`
  - files: tests/functional/mnist_example.ipynb, tests/functional/server_and_protocol.ipynb
  - note: was a known problem. ty reports `import g3_mnist` (the example is put on `sys.path` at run time) and `model_dump_json` on the `Reply` union, which includes `None` and `NoReply`, in two cells. They are no errors at run time.
- G0T42 test the NiceGUI host example f2
  - status: proposed
  - priority: 3
  - check: `uv run --locked pytest --no-cov -q tests/test_embedding_examples.py -k f2_nicegui_host`
  - note: was a known problem. `ui.run_with` changes NiceGUI's global state. `f4`, `f5` and `f6` are tested in a child process (`running_example` in `tests/server_support.py`), and `f2` could be too.
- G0T43 walk through the MNIST example by keyboard
  - status: proposed
  - priority: 3
  - check: `uv run --locked python tools/run_browser_tests.py --only uiKeysMnist`
  - note: was left open by `mnist-experiment`. The walk-through in the check does not exist yet.
- G0T44 say clearly that the browser layer is not built
  - status: proposed
  - priority: 3
  - check: `uv run --locked pytest --no-cov -q tests/test_server.py -k without_a_build`
  - note: was a known problem. Without a build, `asgi_app()` fails at start because the `web/` folder is missing. The tests avoid this with a fake folder.
- G0T56 update the packages that have security warnings
  - status: approved
  - priority: 1
  - check: `osv-scanner scan --lockfile uv.lock --lockfile rust/Cargo.lock`
  - files: uv.lock, rust/Cargo.lock, rust/element-51-core/Cargo.toml
  - cost: 1 to 2 hours
  - note: found on 2026-12-08 with osv-scanner. Only `serde_json` 1.0.154 ships with element-51, in the WASM file (RUSTSEC-2026-0649 and 0650, fixed in 1.0.157; it is pinned with `=` in `rust/element-51-core/Cargo.toml`). The rest are tools: filelock 4.2.4, virtualenv (G0T3), opentelemetry-api 1.45.1, soupsieve 3.0.3 (needs 4.0.0) and tornado 6.5.10. GitHub's Dependabot alerts are off for this repo. Its weekly pull requests for Python packages close unmerged, and https://github.com/Jacopo-DM/element-51/pull/2 (setup-uv 10.3.0 to 10.4.0) is open and passes.
- G0T57 fix the logo's address in the README and build 0.4.0 again
  - status: approved
  - priority: 1
  - needs: G0T56
  - check: `uv run --locked python tools/check_wheel.py && python3 -c "import glob, zipfile; z = zipfile.ZipFile(glob.glob('dist/element_51-0.4.0-*.whl')[0]); t = z.read('element_51-0.4.0.dist-info/METADATA').decode(); assert 'raw.githubusercontent.com/Jacopo-DM/element-51/main/docs/logo.png' in t"`
  - files: README.md
  - cost: about 10 minutes
  - note: the files in `dist/` date from 2026-10-24, before the README's new header, so PyPI would show the old README. The header shows `docs/logo.png` by a relative path, which PyPI cannot show (DESIGN.md, Gotchas). A version on PyPI cannot be replaced, so do this before G0T1.
- G0T58 let the canvas take dreamland's colours and talk to a dreamland frame
  - status: proposed
  - priority: 3
  - check: user. In dreamland's graph example, the canvas has the look's colours and runs without `examples/graph/stand_in.js`, and a test here shows the canvas inside a real dreamland frame.
  - repo: dreamland, in `../207_dreamland`, has its half since 2026-12-09 (dreamland G12T15)
  - cost: about half a day
  - note: element_51 does not use dreamland yet, and dreamland never depends on element_51. A page inside a dreamland frame gets the look's colours as `--dreamland-*` CSS variables and may post `{id, text}` to its parent, getting `{id, accepted}` back (dreamland DESIGN.md, Messages of a frame). The canvas would read those variables with its own map from its theme keys (today the map is in dreamland's `examples/graph/stand_in.js`, 28 of about 42 keys) and post messages in place of opening a WebSocket. The user agreed on 2026-12-09 that the test of the canvas in a real dreamland frame belongs here, so that a dreamland change that breaks the canvas fails in this repo. It needs dreamland as a test dependency, which needs the user's approval.

### G1 skeleton

A Python author defines two node types, edits a graph of them in the browser, saves and loads it, and Python sees the result, all from one command. The six criteria are in DESIGN.md (Specs, skeleton).

- kind: new behaviour
- status: waiting, approved on 2026-10-19
- added: 2026-10-19
- check: user. Run `uv run examples/a_basics/a2_two_nodes.py`. Your browser opens the page, you can add and link nodes and press Run, and Ctrl+C ends it. Then run `examples/c_python_api/c3_save_load.py` and load a saved graph in an open page.

#### G1S1 try-out

The user has seen the six criteria work in their own browser.

- status: waiting
- check: user. The same as for G1. You looked at `a2_two_nodes` before and said it looks good. Not yet seen by eye: the page opening in your own browser, and an open page taking over a loaded graph.

### G2 antimony-theme

The editor looks and feels like Antimony (the CAD tool by Matt Keeter) by default, with themes that can be switched and the credit in the README. The five criteria, which are met, are in DESIGN.md (Specs, antimony-theme).

- kind: new behaviour
- status: waiting, approved on 2026-10-19
- added: 2026-10-19
- needs: G1
- check: user. The same as for G2S1. You accepted the look itself before.

#### G2S1 card-menu

The user has looked at the menus.

- status: waiting
- check: user. Run `uv run examples/d_editor/d4_menu.py` and right-click the canvas, then run `uv run examples/d_editor/d5_card_menu.py` and click the icon in a card's header.

### G3 array-ports

A port can carry an array of any shape and dtype, in place of `Series`, and numpy arrays (and other tensor types through the same adapter interface) convert to and from it. The draft of the success measure is in DESIGN.md (Specs, array-ports). It builds on `wrap-module`, which is done.

- kind: new behaviour
- status: approved
- added: 2026-10-22
- check: user. The MNIST example draws its Plot from an `Array`, `sin` from the Numpy menu takes a whole array, and a graph saved by 0.3.0 looks the same after loading.

#### G3S1 arrays

Arrays travel over links. The spec splits this into smaller subgoals.

- status: proposed
- check: user. The MNIST example draws its Plot from an `Array`, `sin` from the Numpy menu takes a whole array, and a graph saved by 0.3.0 looks the same after loading.

- G3T1 write the spec of array-ports
  - status: proposed
  - priority: 2
  - check: user. Approve the spec in DESIGN.md and the subgoals.
  - files: DESIGN.md

### G4 auto-run-default

`Run automatically` is ticked when the page loads, in place of unticked. The draft of the success measure is in DESIGN.md (Specs, auto-run-default).

- kind: new behaviour
- status: approved
- added: 2026-10-23
- check: `uv run --locked python tools/run_browser_tests.py --only uiKeysAutoDefault`

#### G4S1 ticked

The box is ticked when the page loads.

- status: proposed
- check: `uv run --locked python tools/run_browser_tests.py --only uiKeysAutoDefault`

- G4T1 write the spec of auto-run-default
  - status: proposed
  - priority: 2
  - check: user. Approve the spec in DESIGN.md and the subgoals.
  - files: DESIGN.md

### G5 time-plot

A `Plot` keeps its history across runs, a `Clock` node triggers runs at a rate, and the slider's `tick` input chooses between sampling at every change and sampling at the clock's rate, so a moving slider draws its path over time. The draft of the success measure is in DESIGN.md (Specs, time-plot). It builds on `input-nodes`, which is done.

- kind: new behaviour
- status: approved
- added: 2026-10-24
- check: user. In a new example, a Slider from -10 to 10 feeds a Plot, and numpy's `sin` of it feeds a second Plot. Move the slider, with and without a Clock. One Plot draws the slider's path and the other its sine.

#### G5S1 history

A `Plot` keeps one point per linked input for every run, up to a limit, and the history can be cleared and exported.

- status: approved
- check: `uv run --locked pytest --no-cov -q tests/test_plot_history.py`

- G5T1 write the spec of time-plot
  - status: proposed
  - priority: 1
  - check: user. Approve the spec in DESIGN.md.
  - files: DESIGN.md
  - note: was the next step in Current state. The spec waited for `input-nodes`, because how a job triggers a run needs the slider in place to try it.

#### G5S2 clock

A `Clock` job node runs the graph at its rate, also with the browser closed.

- status: approved
- check: `uv run --locked pytest --no-cov -q tests/test_clock.py`

#### G5S3 tick

A Slider whose `tick` input is linked to a Clock runs the graph only at the ticks, the links survive a save and a load, and all of it works by keyboard, at AA in all themes, with the number of points in the hidden tree.

- status: approved
- check: `uv run --locked pytest --no-cov -q tests/test_tick.py`

### G6 header-gif

The README has a better header GIF. The current one (`docs/images/mnist.gif`, 720 px wide, 17 s) looks soft when stretched to the full width of the README. The user records the page (macOS Cmd+Shift+5) and `ffmpeg` converts it.

- kind: new behaviour
- status: approved
- added: 2026-10-25
- check: user. The GIF at the top of the README on GitHub looks sharp.

#### G6S1 recording

The user's new recording replaces the GIF.

- status: proposed
- check: user. The GIF at the top of the README on GitHub looks sharp.

## Current state

0.3.0 (2026-10-22) is the newest version on PyPI. `pyproject.toml` says 0.4.0, which is prepared but not published (checked 2026-12-08). On 2026-12-03 the history was rewritten to drop the Claude co-author lines, so commit IDs in older notes outside this repo are out of date. CI, Docs and Rust and WASM passed on GitHub for `5b5b69b` (2026-12-07). The docs are live at https://jacopo-dm.github.io/element-51/. Every push needs the user's say-so (CLAUDE.md). A version number on PyPI cannot be reused. dreamland (`2xx_libs/207_dreamland`) can show this editor's canvas since 2026-12-07 (its goal G7, built in its own repo).

On 2026-12-08 the user had this plan converted, approved it, and asked for planning only: no task starts until they say so. The same day they approved the goals G3, G4 and G6 and the tasks G0T4 to G0T7, G0T56 and G0T57, and they have no new ideas. Next: G5's spec first, then the specs and subgoals of G3 and G4. G6 waits for the user's recording. The subgoals of G3, G4 and G6 are drafts that the user has not seen.

## Baseline

Measured 2026-10-20 after the palette goal, Apple silicon, Python 3.13:

- Structure, measured 2026-10-20 after the restructure pass
    (`tools/measure_structure.py`): 80 tracked Python, Rust and HTML files,
    12,688 lines; 5 files over 400 lines (`rust/element-51-web/src/draw.rs` 497,
    `rust/element-51-core/tests/theme.rs` 472, `tools/compress_images.py` 470,
    `rust/element-51-web/src/lib.rs` 455, `rust/element-51-core/src/theme.rs`
    427; before the pass 7, with `lib.rs` at 1147); 2 modules importing more than
    five others (`session.py` 7, web `lib.rs` 6; before 7 and 7); jscpd 5.4.2
    (`--min-lines 8 --min-tokens 70`): 0 clones, 0.00% duplicated, before and
    after.
    After the design and palette work (audit 2026-10-20): 88 files, 14,138 lines;
    6 files over 400 lines (`rust/element-51-core/tests/theme.rs` 652,
    `rust/element-51-core/src/theme.rs` 525, `rust/element-51-web/src/draw.rs` 517,
    `rust/element-51-web/src/lib.rs` 480, `tools/compress_images.py` 470,
    `rust/element-51-core/tests/layout.rs` 405); modules over five imports still 2.
- Structure, measured 2026-10-21 for `restructure-2` (`tools/measure_structure.py`,
    branch `restructure-2` at `05adc80`): 121 tracked files, 27,405 lines; 24 files over 400 lines, of which 13 are
    source and 11 are tests (source: web `draw.rs` 932, `a11y_ui.rs` 826,
    `menu_ui.rs` 805, `lib.rs` 703, core `access.rs` 583, `theme.rs` 561,
    `model.rs` 539, `engine.py` 502, `run_notebooks.py` 495 and
    `compress_images.py` 470 (template copies), `nodes.py` 473, `jobs.py` 438,
    `session.py` 435; tests: Rust `access.rs` 913, `theme.rs` 678, `display.rs`
    631, `layout.rs` 473, `job.rs` 413; Python `test_visuals.py` 735,
    `test_jobs.py` 563, `test_session.py` 515, `test_server_websocket.py` 505,
    `test_engine.py` 450, `test_examples.py` 402); 11 modules over five imports
    (web `menu_ui.rs` 9, `draw.rs` 8, `lib.rs` 7, `input.rs`, `save_png.rs` and
    `a11y_ui.rs` 6, core `access.rs` 6; Python `session.py` 9, `jobs.py` 7,
    `__init__.py` 7 (the public surface), `tests/test_session.py` 6). jscpd 5.4.2
    (`--min-lines 8 --min-tokens 70`, over `src`, `rust/element-51-core/src` and
    `rust/element-51-web/src`: 45 files, 12,053 lines): 2 clones, 18 lines,
    0.15% duplicated (Python 0, Rust 0.22%), both in `menu_ui.rs`. Before the
    first pass this was 0 clones; the first pass ended with 5 large files, the
    audit of 2026-10-20 with 6.
- Structure after `restructure-2`, measured 2026-10-21 (`tools/measure_structure.py`,
    jscpd 5.4.2 with the same options): 133 tracked files, 27,596 lines; 19 files
    over 400 lines, 8 of them source (the six and two template copies named in the
    goal's done entry) and 11 tests; 17 modules over five imports (web `messages.rs`
    11, `draw.rs` 9, `lib.rs` 9, `tree_keys.rs` 9, `draw_card.rs` 8, `input.rs` 8,
    `draw_focus.rs` 7, core `access.rs` 7, Python `session.py` 9, `jobs.py` 7,
    `__init__.py` 7, and six at 6); jscpd 0 clones over 57 files, 12,219 lines.
    The import count rose from 11 because a split piece imports the siblings it
    used to share a file with. Page redraw on the 200-node page, four sets of 11
    runs: medians 1.36, 1.37, 1.45, 1.65 ms (before: 1.3 to 1.6 ms), inside the
    budget of 4 ms. Key walk-throughs on the rebuilt page: `uiKeys` 90 of 90,
    `uiKeysDisplay` 16 of 16, `uiKeysJob` 21 of 21.
- Speed, measured 2026-10-20 after the speed-up pass (Apple silicon arm64, macOS
    27.0, Python 3.13 under uv, WASM built with the release profile, the page in
    the built-in browser pane; before in brackets):
    - Python, 2000-node chain, 11 runs each (`tools/bench_python.py`): build
        median 795 ms, range 783 to 889 [2059, 1942 to 2825]; `run` median 5.7 ms,
        range 5.6 to 6.1 [490, 481 to 585]; snapshot JSON median 1.8 ms, range 1.8
        to 2.0 [1.8]. Build is still quadratic (the immutable graph copies its
        tuples on every edit), 4000 nodes was not re-measured.
    - Page, 200 nodes (`tools/bench_page.js`): redraw median 0.21 to 0.22 ms per
        wheel event over four sets, range 0.207 to 0.520 [3.3 to 3.5, 3.26 to
        4.06]; page load median 13.3 ms, range 10.6 to 21.1 [22.3, 20.6 to 46.8;
        14.8 in another set]: the load did not change, and the sets differ by more
        than their own ranges, so load numbers need a same-session before and
        after.
- UI baseline, measured 2026-10-20 (dark and light, `tools/ui_states.py`, axe-core
    4.14.0 with the wcag2a, wcag2aa, wcag21aa, wcag22aa and best-practice tags,
    in the built-in browser pane at 1280 wide). Screenshots in
    `docs/ui-baseline/`: `dark-1280-default`, `-menu` and `-run-and-banner` (the
    search, card menu, 375 wide and light banner captures were deleted on
    2026-10-21 as unreferenced; git history has them).
    - axe violations, rule (impact): nodes. Default state, both themes: `label`
        (critical) 1, `landmark-one-main` (moderate) 1, `page-has-heading-one`
        (moderate) 1, `region` (moderate) 2. After Run, `region` 3. With the menu
        showing "No matching node", `color-contrast` (serious) 1 (4.01:1) and
        `region` 5. Card menu, banner: nothing beyond these.
    - Theme colour pairs below AA (computed from the theme files, WCAG ratio):
        `placeholder` on `field` 1.64:1 (both themes); `text_dim` on
        `header_skipped` 2.88:1; `run_hover_text` on `run_hover` 3.34:1; in
        `antimony-light` the `selected` outline on the canvas 1.14:1. Passing:
        title 6.11, label 7.51, field text 10.00, Run 13.47, card icon 3.01
        (a graphic, needs 3).
    - Raw values in `static/index.html` (81 lines): 0 hex colours; 12 distinct
        pixel values (1, 2, 3, 4, 5, 6, 8, 10, 12, 14, 16, 90), 2 font families
        (both variables), 5 border radii, 2 box shadows, 2 z-indexes, 0
        transitions, 0 media queries. Everything else is `var(--...)` from the
        theme: 33 colours, 4 port types by 2 sides, 25 metrics, 21 page keys and
        6 fonts, in each of the two themes.
    - After the pass (2026-10-20): axe violations 0 in both themes in the default
        state, after Run, the menus and the palette box; theme pairs below AA 0
        (the native test `every_built_in_theme_meets_aa_wherever_it_draws_text_or_graphics`);
        page parts with a `:focus-visible` style: all 8 (was 1). Raw values in
        `index.html`: still 0 hex colours.
    - Components: 1 button kind (Run) plus the banner's Dismiss, 2 menus (add-node
        and card) of one button style, 1 search box, value boxes (text, checkbox).
        No near-duplicates.
    - The harness is semi-automatic: `uv run python tools/ui_states.py
        [--theme antimony-light]` serves a fixed graph on port 8768 and
        `tools/ui_states.js` sets a state; Claude then takes the screenshot in the
        browser pane. The pane scales a 1280 wide viewport to an 800 by 500 image,
        so fine detail is lost; 768 and 1920 wide and the card menu in the light
        theme were not captured (the matrix is cut because the page has one screen
        whose states differ only in the page parts).
- Redraw time per frame, measured 2026-10-21 before the speed-up-frame pass (Apple
    silicon arm64, macOS 27.0, WASM built with the release profile, the built-in browser
    pane at 1024 by 768 CSS pixels, device ratio 2, tab fronted, `document.hidden` false;
    4 sets of 11 batches of 100 wheel events, median per set, range of the batches in
    brackets): 200 chained nodes (`uv run python tools/bench_page.py`) 1.55, 1.55, 1.51,
    1.52 ms [1.18 to 1.88]; 12 picture cards, each with a `side` value box and Run
    pressed (`--workload pictures`) 1.22, 1.22, 1.16, 1.16 ms [0.86 to 1.41]; one
    100,000-point series linked to a Plot (`--workload chart`) 0.62, 0.52, 0.59, 0.58 ms
    before Run and 2.36, 2.55, 2.48, 2.44 ms after Run [2.13 to 3.41]. Between sets the
    medians differ by up to 0.1 ms, so a gain has to be bigger than that. Without value
    boxes the 12 pictures take 0.85 to 0.95 ms (0.57 to 1.61), so the value boxes cost
    about 0.3 ms. The 0.21 ms recorded on 2026-10-20 still does not reproduce; the
    ablation below shows where today's 1.5 ms goes. This benchmark times the page's own
    work to record each frame (JS and WASM time), not the browser's later painting.
- ruff format, ruff check, mypy, ty: pass.
- pytest: 221 passed, 100% coverage, about 8 s (includes every example).
- cargo fmt, clippy (`-D warnings`), test: pass, 153 tests.
- After the `purple-synthwave` theme (2026-10-21): pytest 225 passed at 100% (about 8 s
    alone; 14 to 22 s while the machine was busy), cargo fmt, clippy and 153 tests pass
    (the new theme runs through the existing loops over `THEME_NAMES`), ruff, mypy and ty
    pass, the docs build with `-W` has 0 warnings; axe was not re-run on the new theme.
- `tools/build_wasm.py`: builds, about 7 s from cold.
- By hand in the browser pane: the two-output example shows `3 q` and `2 r` on
    the node's rows; the class-form example runs and its menu lists the class
    names; a long text value is trimmed with an ellipsis to fit its row; a node
    added in the browser is still there after a reload, with the run values
    cleared; with `c2_live_push.py` an open page shows each node the script
    adds, with no reload, and Run then gives 2.0 to 6.0; with `d1_big_graph.py`
    a node drags and its move survives a reload, the wheel zooms and empty
    canvas pans, Delete removes the selected node (its links go) or the selected
    wire, and Run then shows `has no value` downstream; with `d2_values.py` typed
    numbers change the Run result, `abc` in a number box is refused with a message
    and the box restored, the boxes follow pan, zoom and drag, and the values and
    a ticked box survive a reload; with `d3_undo_redo.py` Ctrl+Z undid a drag and
    a node delete (the node came back with its links) and Ctrl+Shift+Z redid a
    move, and the result survived a reload; with `e1_light_theme.py` the canvas is
    light grey with a dot grid, the cards stay dark and a selected wire is dark;
    with `d4_menu.py` the right-click menu has Math > Trig > sine flyouts, the
    search box lists matches with their paths, Enter adds the first and Escape
    closes, and the flyouts flip left near the right edge; with `d5_card_menu.py`
    the icon opens a Delete node popup, the click removes the node and its links,
    Cmd+Z restores them, and Escape or a click elsewhere closes it.

- Structure, measured 2026-10-22 for `restructure-3` (`tools/measure_structure.py --jscpd`, on
    `main` at `b563658` plus the notes commit): 145 tracked files, 30,898 lines; 23 files over 400
    lines (11 tests, 12 not: core `theme.rs` 568, `model.rs` 558, `display.rs` 454, web `input.rs`
    464, `engine.py` 502, `nodes.py` 473, `jobs.py` 438, `session.py` 435, the example `g3_mnist.py`
    806, and the template copies `run_notebooks.py` 495 and `compress_images.py` 483); 18 modules
    over five imports (11 on 2026-10-21; web `messages.rs` 13, `input.rs` 11, `lib.rs` 10,
    `draw.rs` 9, `tree_keys.rs` 9, Python `session.py` 9, the rest 6 to 8). jscpd 5.4.2 (same
    command and folders as 2026-10-21): 2 clones, 28 duplicated lines (0.21%), both Rust:
    `display.rs` 390-401 with `paper.rs` 118-129 (12 lines, the padded value range of a chart) and
    `layout.rs` 180-195 with 203-218 (16 lines, `node_at` and `handle_at` each find the topmost
    node by the same walk). Vulture found nothing at 80% in `src` (the 20 hits at 60% were pydantic
    and `Protocol` members). After the pass (same day): 0 clones, 0 duplicated lines (0.00%); 145 files, 30,905 lines; 23 files over 400 lines and 18 modules over five imports, unchanged.

- Browser tests, measured 2026-10-22 for `browser-tests` (`uv run python tools/run_browser_tests.py`,
    Chromium 156.0.8078.4 headless shell, playwright 1.64.0, this Mac, the optimised wasm build):
    `uiKeys` 90 rows 18.9 to 19.4 s, `uiKeysDisplay` 28 rows 7.9 to 8.1 s, `uiKeysJob` 21 rows
    3.5 s, `uiKeysAuto` 21 rows 6.1 to 6.2 s; the whole run 37.2 to 37.3 s wall (3 runs, 160 of
    160 rows). A row broken on purpose gave `FAIL` with its step and exit code 1.

## Open questions

Oldest first.

- G3: how large may an array on the wire be (a `Series` is 100,000 values)?
- G3: is a 2-D array shown as a picture or as a table?
- G3: does the file format need a change? A saved file holds no port types (only values, positions, links and series colours keyed by input name), so maybe none. The spec checks this.
- G4: does `serve(auto_run=False)` let a host keep the old start? Nobody has asked for it, so not by default. A job node must never start by itself.
- G5 comes first. Does G3 or G4 come next? Proposed: G3. G4 and G5 touch the same files (the run triggers and `autorun.rs`).
- G5: how does a job trigger a run of the graph? Today the engine runs a node after a job only when the job ends, so this is new.
- G5: what type is the `tick` port, a counter `int` from the Clock or a new port kind?
- G5: does a Run press also append a point? Recommended: yes, it is a run.
- G5: how many points does the history hold?

## Old records

### Finished goals

#### restructure-3: done (2026-10-22)

Commits `restructure-3` branch: the plan, `bounds` shared by `display.rs` and `paper.rs`, `topmost_hit` shared by `node_at` and `handle_at`. jscpd clones 2 to 0; the other numbers are reported, not targeted. Skipped on purpose (DESIGN.md, Rejected approaches): the modules over five imports and the large non-test files.

#### restructure-2: done (2026-10-21)

Commits `ed4f9d0..HEAD` on branch `restructure-2` (plan `ed4f9d0`, menu keys
`0750299`, menu split `fa3f502`, tree split `e3aec4a`, draw split `f9786a3`, run
and job flow `092766a`, access split `ba3abd7`, last clone, and the closing
notes). Source files over 400 lines 13 to 8 (all eight left alone on purpose:
`theme.rs`, `model.rs`, `engine.py`, `nodes.py`, `jobs.py`, `session.py` and the
two template copies in `tools/`), clones 2 to 0, web `draw.rs` 932 to 371 lines,
`menu_ui.rs` 805 to 375, `a11y_ui.rs` 826 to 369, `lib.rs` 703 to 342, core
`access.rs` 583 to 361. Modules over five imports went up, 11 to 17: the new
pieces still call each other (see Baseline). Tests unchanged (397 Python, the
Rust suites) except `use` lines and the file lists of the source-reading tests.

#### restructure: done (2026-10-20)

Commits `cb1bcef..HEAD` on branch `restructure` (measure `344926c`, web split
`17cd41d`, test split `23147f2`, ports `8921851`, and the closing notes). Files
over 400 lines 7 to 5, modules over five imports 2 to 2 (the web `lib.rs` went
from 7 to 6, `session.py` stays at 7 by design), clones 0 to 0; left alone on
purpose, with reasons, in DESIGN.md. Tests unchanged: 220 Python, 122 Rust.

#### speed-up: done (2026-10-20)

Commits `07b23ea..ccae47e` (benchmarks `31bfc0f`, engine
`8f32a97`, edits `50951b2`, drawing `2998ad8`, and the closing notes). Python
`run` on a 2000-node chain 490 to 5.9 ms, build 2059 to 795 ms; redraw of a
200-node page 3.4 to 0.21 ms; page load unchanged. The numbers, the decisions and
the Tier 3 items left alone on purpose are in DESIGN.md.

#### ui-design-pass: done (2026-10-20)

Commits `8875174..a6db7ac` on branch `ui-design-pass` (palette-try is `a6db7ac`; baseline `df9e4fa`, direction `b970c4e`, tasks 1 to 4 `d14ea61`, `8f96e6b`, `9ea1cd9`, `f0bb318`). axe-core
violations 5 rules to 0 in both themes in every state checked; all theme colour
pairs at WCAG 2.2 AA, enforced by a native test; focus and press states on every
page control; the soft modern look in both themes. The numbers and screenshots
are in DESIGN.md (Results). Left alone on purpose, with reasons, in DESIGN.md.
The canvas's own keyboard and screen-reader access became the goal `canvas-accessibility` (done 2026-10-21).

#### canvas-accessibility: done (2026-10-21)

Commits `4a7893b..` (task 27) to the commit "Say when a run ends through the status line"
(task 33), branches `canvas-access-27` to `canvas-access-33`. Everything a mouse does on
the canvas now has a keyboard route (the keys are in DESIGN.md, under "canvas-accessibility
spec"), a hidden tree mirrors the graph for screen readers, and a status line says what
happened, including refusals and the end of a run. Measures, numbers and the changes from
the spec are in DESIGN.md (Results, and the spec's task outcomes). Left alone on purpose:
the Tier 3 items below. Not verified: a real screen reader (VoiceOver) and axe-core in the other
two themes for tasks 28 to 33 (no new colour). The redraw median at 200 nodes was measured
on 2026-10-21 (Known problems).

#### Experiment goals (approved 2026-10-21)

The user wants to set up a simple experiment visually, for example MNIST
classification: a node that shows a sample image, a node that starts a training
run, and a node that plots the live results. Four goals, in this build order.
They start after `canvas-accessibility`, which is done (the user's
choice, 2026-10-21: every new part is then written to be reachable by keyboard
and screen reader from the start; they touch the same files: `draw.rs`,
`a11y_ui.rs`, `index.html`, `layout.rs`). Constraints for all four: no new
runtime dependency (numpy and anything else the example needs go in the `examples`
group, each package approved by name, source and size before it is installed);
the `examples` group is a default group, so it installs on every `uv sync` and in CI,
which keeps it light (numpy only); tests and CI never download; a user's own
data is never touched; every new page part is labelled, operable by keyboard, AA
in all themes, and described in the hidden tree.
Non-goals for all four: a GPU or a distributed run, resuming a run from a
checkpoint, zoom or pan inside a chart, editing images, a dataset catalogue in
the library (datasets live in examples), and running two jobs of one node at once.

#### visual-ports: done (2026-10-21)

Commits `d871b5b..HEAD` on `main` (tasks 34 to 38, tasks `box-summaries` and `code-colours` after
the user tried it). Pictures and series are port kinds, a card shows a picture or a chart, `PlotNode`
grows a row for each link, Save as PNG is in the card menu, the hidden tree describes each display,
and `docs/visual-ports.md` explains it. All seven criteria are met (spec and results in DESIGN.md);
axe-core reports 0 violations in the new states in all three themes. Left open, with reasons, in
Known problems: the 12-picture-card redraw budget (1.0 ms) is missed, a real download and a real
screen reader were not tried, and the narrow window and touch were not checked.

#### job-nodes: done (2026-10-21)

Commits `005c802..HEAD` on `main` (tasks 1 to 7). `element_51.JobNode` (a step form and a work form), a
`JobRunner` on daemon threads, the start, stop, job update and refusal messages, a job row on the
card (Start, Stop, state, bar), live Plot and picture updates, the run after a job, keyboard and
screen-reader access, and the Run button's running state. All ten criteria are met (spec and
decisions in DESIGN.md; `docs/jobs.md`; `examples/g_experiments/g2_job_nodes.py`;
`tests/functional/jobs.ipynb`). Left open, in Known problems: nothing newly; the separate-process
variant is the goal `job-isolation` (below, also done).

#### job-isolation: done (2026-10-21)

Commits `0b396e9..HEAD` on `main` (task 8). `isolated = True` on a `JobNode` class runs the job in
a child process (spawn): Stop asks, then kills the process 0.5 s later; a child that dies ends
`failed` with its exit code; a class a child cannot import (inside a function, off the import
path, typed into a notebook or a prompt) is refused at Start with a reason. All five criteria are
met (spec and decisions in DESIGN.md; `docs/jobs.md`, "A job in its own process"; `Stubborn` in
`examples/g_experiments/g2_job_nodes.py`; the last section of `tests/functional/jobs.ipynb`).

#### auto-run: done (2026-10-21)

Commits `e516835..2cfd6ea`. A `Run automatically` box next to Run: unticked at every load,
runs the graph once when ticked (added at the user's request on 2026-10-21) and 300 ms after the last change that alters a result (never a move, never a
job), Run is `aria-disabled` while ticked, a change during a run says "Still running, will
run again" and starts one more run when it ends, one replaceable error banner that a
passing run clears, and a red `card_error_border` on every failed node. The rule is
`autorun.rs` in the core crate (8 native tests); the page side is `autorun_ui.rs`;
`tools/ui_keys.js` has `uiKeysAuto` (21 rows). The user's own try-out is still to come
(`examples/d_editor/d6_auto_run.py`); axe, a real screen reader, a narrow window or touch
and the light theme's red border were not checked.

#### mnist-experiment: done (2026-10-21)

Commits `6f9fb97..HEAD` on `main`. `examples/g_experiments/g3_mnist.py`: `MnistSample` (a picture, its
label and its dataset), `Train` (a job, 128 hidden units and 30 epochs by default, a point every
100 batches) and a Plot, in numpy only; the data (MNIST 11.6 MB from Google's cvdf-datasets,
Fashion-MNIST 30.9 MB from Zalando's GitHub) download in `main()` into `__data__/` with a pinned
sha256 per file. Measured on this Mac: MNIST 97.7% in 7 s, Fashion-MNIST 87.8% (DESIGN.md,
Results). `tests/test_mnist_example.py` (31 tests, fake data), a row in `tests/test_examples.py`
and a fixture that runs every example from an empty folder, `docs/experiments.md`. The user's own
try-out is still to come; the keyboard walk-throughs do not cover this example.

#### card-resize: done (2026-10-22)

A grip in the bottom right corner of a picture or chart card resizes it; the size is part of the graph (Python sees it,
save and load keep it as format version 3, undo covers it). The choices were mine when the user said go (DESIGN.md,
"card-resize spec"); the user's own try-out is still to come. Not done: resizing by keyboard (the hidden tree has no
resize action), so a screen reader user cannot resize. The user chose not to add it
(2026-10-22; DESIGN.md, Rejected approaches).

#### readme-gif: done (2026-10-22)

The MNIST demo GIF (`docs/images/mnist.gif`, 17 s, 4 fps, 720 px, 32 colours, 220 KB) cut with
`ffmpeg` from the user's screen recording; it replaces the top picture of the README.

#### series-colour: done (2026-10-22)

Commits `cdfc9e7..3c42128` on branch `series-colour`: the `SetColour` edit and file version 4,
the drawing, the colour box and reset button, the example `d7_series_colours.py`, docs and notebook
cells. Left alone on purpose (Tier 3): a live preview while the colour window is open, a hex text
box, a Python call `app.set_colour` (`app.apply(SetColour(...))` works), a colour for anything but
a series line.

#### save-as-csv: done (2026-10-22)

Branch `save-as-csv`: the core `csv` module (`chart_csv`, `csv_data_url`, `csv_file_name`),
`CardAction::SaveCsv` on chart cards, `download.rs` shared with Save as PNG, `save_csv.rs`, five
rows in `uiKeysDisplay` (28 of 28), docs and the `g3_mnist.py` notes. Left alone on purpose (Tier 3):
a separator or decimal-mark choice, a CSV of a picture's pixels, copy to the clipboard.

#### matplotlib-png: done (2026-10-22)

Branch `matplotlib-png`: matplotlib, numpy and pillow as runtime dependencies, `figures.py`
(`chart_png`, `picture_png`, `darken_to`), the `png_chart`, `png_picture` and `png_reply` messages,
`save_png.rs` rewritten to ask Python (the plan said it would be deleted; it stayed as the thin
sender and downloader), `paper.rs`, `png.rs`, `paper_ui.rs` and their tests deleted, the notebook
`figures.ipynb`, docs. Left alone on purpose (Tier 3): a PDF or SVG file (matplotlib writes them,
nobody asked), a figure size or style choice, log axes, a title, a theme-following figure.

#### speed-up-frame: done (2026-10-21)

Tasks 1 and 2 kept (wires that cannot reach the view are not drawn, the grid's dots are one path
with one fill): 200 nodes 1.55 to 1.4 ms, 12 pictures 1.2 to 1.0 ms, chart after Run 2.45 to
2.15 ms. Task 3 (a much cheaper grid) skipped at the user's word on 2026-10-21 and tasks 4 to
6 before it; the reasons are under Rejected approaches in DESIGN.md.

#### functional-notebooks: done (2026-10-21)

Five notebooks in `tests/functional/` (`nodes_and_running`, `save_and_load`, `themes`,
`pictures_and_series`, `jobs`), the runner `tools/run_notebooks.py`, pre-commit hooks at commit
and at push, and a coverage table with a test (commits `87d29d6` to `90b5d36`). On 2026-10-22
the user asked for the rest: `editing` (the edit records and their refusals, card resize),
`server_and_protocol` (the handler in-process, then a real WebSocket on a free port with a
stand-in page; if the machine blocks local sockets that half stops without failing) and
`mnist_example` (the example's functions on made-up pictures, no download). Every public module
now has a notebook. Not covered by any notebook: the Rust canvas and the browser page
(auto-run, Save as PNG, the resize grip, the colour of a series), by their nature. Decisions are
in DESIGN.md.

#### plot-polish: done (2026-10-21)

The user asked for plots that look more professional and approved three steps. Done: a legend
row above the plot in place of the labels on the lines, a y axis that aims for five labels, a
faint grid with the two axes at full strength, thicker round-capped lines, and a chart area
0.85 of the card width high (was 0.6). Left out on purpose: a hover readout (offered, not
wanted). Not checked: the light theme and the palettes by eye (colours are the existing theme
ones), `uiKeysDisplay` and axe (the page DOM did not change), and a chart of more than three
lines.

#### card-polish: done (2026-10-21)

See-through wires over cards, the value beside a linked input's source, and View source
code in the card menu (tasks 39 to 41, commits `b58112d`, `beba7d1` and the task 41
commit). Decisions and numbers are in DESIGN.md (the card-polish section, and Results).
Left out on purpose: renaming a node, which needs a display-name field in the saved file
(useful when many nodes share a type; for after the experiment goals).

#### palette-try: done (2026-10-20)

Pasting a Coolors link in the page (menu button at the top right, Load palette from Coolors link) applies
the palette to the page's colours at once; kept until reload; text readable at AA
whatever the palette. Tests, behaviour and the mapping rule are in DESIGN.md
(Results and Decisions); example `examples/e_look/e3_palette.py`.

#### browser-tests: done (2026-10-22, `ddfc27d..5bea6c0` and the CI fix after it)

`uv run python tools/run_browser_tests.py` runs the four walk-throughs of `tools/ui_keys.js` in
Playwright's headless Chromium: 160 of 160 rows, 37.2 to 37.3 s on this Mac; a row broken on
purpose gives `FAIL` and exit code 1; the pre-push hook runs it; the `browser` job of
`rust.yml` passed on GitHub (3 min 40 s with the toolchain and the Chromium install). Spec and
decisions: DESIGN.md, `browser-tests spec`; numbers: Baseline and the Results rows.

#### wrap-module: done (2026-10-22)

Branch `wrap-module`, commits `e0c32cd..` (plan, then tasks 1 to 4). `element_51.nodes_from_module` and
`nodes_from_ufuncs` return a `Scan` of nodes and skips (`src/element_51/wrap.py`); numpy 2.5.4 gives 85
nodes and 5 skips; examples `h1_numpy_ufuncs.py` and `h2_own_module.py`, `docs/wrapping.md` (my draft,
for the user's review), `tests/functional/wrapping.ipynb`. All four criteria are met (spec and decisions in
DESIGN.md, `wrap-module spec`; numbers in Results). The user's own try-out is still to come. Left alone
on purpose (Tier 3 below): sub-menus by kind, a name prefix option, a `scipy.special` test, numpy functions
that are not ufuncs. Known limit, in Known problems: the four `logical_*` nodes take floats.

#### default-nodes: done (2026-10-24, `bd3c250..3bbcfd4`)

Every `App` offers `Plot` in `Default nodes/Output nodes`, your nodes go under `User defined nodes`, `defaults=False` gives the 0.3.0 menu, and a clashing name or a listed `PlotNode` raises (spec in DESIGN.md, `default-nodes spec`). Example `d8_default_nodes.py`. Not released: it carries 0.4.0, because a script that lists `PlotNode` stops working. `input-nodes` and `time-plot` build on it.

#### input-nodes: done (2026-10-24, `ef43ec5..9317e8c`)

`Float`, `Integer`, `Text`, `Flag` and `Slider` are default nodes in `Default nodes/Input nodes` (`src/element_51/inputs.py`). The slider is an HTML range input over the canvas on the card's `value` row; a drag is one undo step; the hidden tree says `Value 3.2, from -10 to 10.`. `a3_arithmetic.py` uses `Float`; new example `d9_slider.py`; fifth walk-through `uiKeysSlider`. Not released (0.4.0). `time-plot` builds on it. Left alone on purpose (Tier 3): an integer slider, a step or log-scale option, a vertical slider.

### Current state until 2026-12-08

Phase: executing the task list. Done: walking skeleton, rename to `element-51`,
the restructure, speed-up and ui-design-pass passes and the `palette-try` goal (all 2026-10-20), tasks 1 to 15 and 18 to 26 plus 6a (push), 16 (rename) and 17 (rounded look); the skeleton
goal is complete and the antimony-theme goal has criteria 1 to 5 met (the graph
runs, saves, undoes and has the Antimony look, a light theme, a nested menu and
the README credit).
0.1.0 was published to PyPI by the user on 2026-10-20 (built from commit
`5c9a3c0`, tagged `v0.1.0`). 0.1.1 followed on 2026-10-21 (tagged `v0.1.1`) only to
add the GitHub link to the PyPI page (`[project.urls]`). 0.2.0 was published by the user on
2026-10-21 (wheel and sdist on PyPI, checked by Claude; tagged `v0.2.0` on `5431305` and
pushed). A version number cannot be reused. 0.3.0 was published by the user on 2026-10-22 (wheel and sdist on PyPI, sizes
checked against `dist/` by Claude; tagged `v0.3.0` on `c414bc4` and pushed). Since 0.2.0 the
repo added the hover text on series boxes, the card resize handle (format version 3), series
colours (format version 4), Save as CSV and a matplotlib Save as PNG (matplotlib, numpy and pillow became
runtime dependencies); this is what 0.3.0 carries. The user's first publish attempt on 2026-10-21
was garbled by the app's command box and did not run; whatever was typed at its silent prompt
may have shown on screen, so the user was told to revoke both that token and the older exposed
one on pypi.org. On 2026-12-08 the user said that all the tokens were removed.
The third built-in theme `purple-synthwave` (the user's favourite Coolors palette) was
added on 2026-10-21; it shipped in 0.2.0, together with the classifiers.
The menu was reworked on 2026-10-21 at the user's request (branch `menu-and-default-theme`):
the menu button sits at the top right, `Try palette` is `Load palette from Coolors link`,
a new `Select theme` entry lists the three built-in themes and switches at once, and
the default theme is now `purple-synthwave`. The user closed their unfinished second
point on 2026-10-21 (nothing more to add; the link box keeps its grey placeholder hint).
Next step: the user publishes 0.4.0 (the command is in CLAUDE.md, Commands) and tags `v0.4.0`; `origin/main` holds the version bump `c2b1724` (pushed 2026-10-25); then the spec of `time-plot`. The user proposed `header-gif` (a better README header GIF) on 2026-10-25; it needs approval and a spec. 0.3.0 is released (2026-10-22). The examples below were tried by the user on 2026-10-22 and are fine. The examples were: `uv run examples/d_editor/d7_series_colours.py` (the colour box and the small `x` beside each `series_N` name on the Plot, a dark colour for the red mark, Ctrl+Z, a reload; Save as PNG and Save as CSV in the Plot's card menu), `uv run examples/g_experiments/g3_mnist.py` (Start on `Train`, then Save as CSV and Save as PNG on the Plot; the PNG now comes from Python, so the first one takes about a second), `d6_auto_run.py` and the resize grip. The release is 0.3.0 (new runtime dependencies matplotlib, numpy and pillow, a new file format version). `wrap-module` is done and merged into `main` and pushed; the user's own try-out is still to come: `uv run python tools/build_wasm.py` if needed, then `uv run examples/h_wrapping/h1_numpy_ufuncs.py` (right-click, the `Numpy` flyout; Run) and `uv run examples/h_wrapping/h2_own_module.py`, and a read of `docs/wrapping.md`. `default-nodes` is done on `main` (2026-10-24; pushed, not released); the user tried `d8_default_nodes.py` on 2026-10-24 and said it looks good (the `DEFAULTS = False` half was not confirmed). `input-nodes` is done on `main` (2026-10-24, pushed); the user's own try-out is still to come: `uv run examples/d_editor/d9_slider.py`. The release 0.4.0 is prepared (2026-10-24: version bumped in `pyproject.toml` and `uv.lock`, `dist/element_51-0.4.0` wheel and sdist built, `tools/check_wheel.py` passed); the user publishes it, then tags `v0.4.0`. It carries `default-nodes` (scripts that list `PlotNode` now fail) and `input-nodes`. Next: the goal `time-plot` (approved, needs its spec), then `array-ports` (direction approved, replaces `Series`) and `auto-run-default`, each needing its approval and spec with `/zz-02-project-plan`. Done and pushed 2026-10-21 and 2026-10-22: `restructure-2`, `restructure-3`, `speed-up-frame` (task 3 skipped), `visual-ports`, `card-polish`, `job-nodes`, `job-isolation`, `plot-polish`, `auto-run` (ticking also runs once), `mnist-experiment`, `png-paper` (its PGFPlots PNG was replaced the same day), `card-resize`, `series-colour`, `save-as-csv`, `matplotlib-png`, the notebooks `editing`, `server_and_protocol`, `mnist_example` and `figures` (nine in all), and the small requests `box-summaries`, `code-colours`, the source panel closing on Escape or a press outside (button says Close), the series box bare number with a hover text, the overlap fix (a card on top hides the boxes and ports under it), the lighter `purple-synthwave` card title, a contrast pair for the resize grip, and `certifi` 2026.10.19 (osv-scanner), the README GIF (`docs/images/mnist.gif`, 220 KB, now the top picture), 0.3.0 (published by the user, tagged `v0.3.0`) and `browser-tests` (`tools/run_browser_tests.py`, pre-push hook, `browser` job in `rust.yml`). GitHub CI, Docs and Rust and WASM passed for every push up to `5bea6c0` except that its CI run failed (three embedding tests, fixed in `706edc9`: see DESIGN.md, Gotchas); CI, Docs and Rust and WASM passed for `685196e`, `d4b79f2` and `fd47f4a` (read 2026-10-23 with `gh run list --branch main --limit 6`). A push now takes about 57 s because the pre-push hook runs the notebooks and the browser walk-throughs. `vulture`, `pip-audit`, `gitleaks` and `osv-scanner` are installed globally (2026-10-22, approved); gitleaks found nothing in 258 commits.
Tasks 34 (a picture on a card), 35 (a series and a one-line chart), 36 (rows that grow with links), 37 (Save as PNG) and 38 (accessibility and docs) are done: see DESIGN.md, Results and the spec's task 34
outcome, and try it with `uv run python examples/g_experiments/g1_picture_and_plot.py`
after `uv run python tools/build_wasm.py` (it now also shows a `training` node feeding two
lines to a `Plot` node whose rows grow with its links). `canvas-accessibility` is done, so every new part of
the experiment goals is built to be reachable by keyboard from the start. The user's own try-out (below) is still pending, and so
is trying the keyboard use with VoiceOver (Cmd+F5 on this Mac: Tab to the graph, then the arrow
keys).
`examples/a_basics/a1_hello_world.py` is now a one-node example (the template is
`examples/template.py`); it serves with `uvicorn` on `HOST` and `PORT` set at its top, so a
script can choose the address (`element_51.serve` always uses `127.0.0.1`). On 2026-10-21 the user asked
Claude twice to stop their own example to free port 8765 (`a1_hello_world.py`, pid 2151, then
`g1_picture_and_plot.py`, pid 56292); each was a one-off leave, not a standing one. No example of
theirs was running at the end of that day. Never kill a process of theirs unless they ask, and use
another port for Claude's own checks (8766 to 8769).
To try the newest work: `uv run python tools/build_wasm.py`, then
`uv run python examples/e_look/e3_palette.py`, open http://127.0.0.1:8765, press
the menu button at the top right, choose Load palette from Coolors link and paste
`https://coolors.co/acadbc-9b9ece-6665dd-473bf0-000500` (stop any example already
on port 8765 first).
The README and docs drafts were reviewed and merged on 2026-10-20.
Waiting on the user: their own try-out of goal
`skeleton`, a look at the menus (examples `d4_menu` and `d5_card_menu`), the new
page look and the palette box; they have looked at `a2_two_nodes` and said it
looks good. The sharpness question below needs their screenshot.
Nothing is uncommitted in this repo (checked 2026-10-22);
`origin/main` was pushed up to `5d5f73a` on 2026-10-24 at the user's say-so (the 2026-10-23 audit follow-ups, the `default-nodes` and `input-nodes` goals; the audit follow-ups were: the `.gitignore` Icon line, the `tasks.json` exception in CLAUDE.md, two Conclusions cells, the unused `WHITE` constant, the notes update).
No local branch is left but `main`: every merged branch was deleted at the user's say-so
(the last seven, `wrap-module` and the six branches of the 2026-10-23 follow-ups, on 2026-10-23; before that `browser-tests`, `release-0.3.0`, `embed-examples` and the remote Dependabot `setup-uv-10.3.0`, on 2026-10-22).
In `~/Functions`, the VS Code profile settings and the project template
settings were committed, the `.bak` files deleted and `*.bak` ignored, and its
merged branches deleted, all at the user's say-so. The repo was pushed on
2026-10-21 to https://github.com/Jacopo-DM/element-51 (public; `main` and the tags
`v0.1.0` and `v0.1.1`); every later push needs the user's say-so. New commits in this repo use
GitHub's noreply address (`git config user.email`, set locally); the first 116 keep
the user's own address, which is already public in `ci-group/ariel`, so no rewrite
was done (user's choice). The user approves each task start and each branch deletion in one
reply ("Yes, start task N, and delete the merged branch ...").
On GitHub (2026-10-21, all at the user's say-so): GitHub Pages is on (build type
`workflow`) and the docs are live at https://jacopo-dm.github.io/element-51/; the
repo's About homepage is that address; Dependabot (`.github/dependabot.yml`: weekly
for github-actions, uv and pre-commit, one grouped pull request each, and cargo in `/rust`
ungrouped, since 2026-10-24) is running; the workflows `CI`, `Rust
and WASM` and `Docs` ran for the first time and passed (the first Docs run failed
only because Pages was off, then passed after the user enabled it). The README has
seven badges, a header screenshot (the `purple-synthwave` theme) and a Looks section;
its Python badge is a fixed `python 3.13+` image until 0.1.2, because the live one
reads classifiers that the published releases do not have. The next release (0.1.2 or
0.2.0) carries the classifiers, the `purple-synthwave` theme and the README on the
PyPI page; PyPI's page for 0.1.1 shows the old README.

### Tasks until 2026-12-08

Tasks 1 to 15 approved 2026-10-19; tasks 1 to 15 are done (removed from the
list below, their detail is in DESIGN.md and git). A task added later needs its
own approval in words. Sizes are estimates by analogy with the skeleton (about
80 lines of Python, 60 of Rust); there is no measured data yet. Every area below is new code, so no existing test pins it; each task
writes its tests first. `element-51-web` is checked by hand in the in-app
browser, and its logic goes into `element-51-core` where `cargo test` covers it.

#### Goal `skeleton`, Tier 1: walking skeleton

Done: tasks 1 and 2 (node types reach the browser; edits synced with ack and
rollback).

#### Goal `skeleton`, Tier 2 (ordered by value over risk plus cost)

Done: tasks 3 (run the graph), 4 (several outputs, class-form nodes), 5
(reload keeps the graph; no product code was needed) and 6a (Python pushes to
open browsers; added 2026-10-19 at the user's choice, detail in DESIGN.md), 6
(save and load as versioned JSON), 7 (pan, zoom, move, select, delete), 8
(value editing with HTML inputs), 9 (undo and redo), 10
(`a2_two_nodes.py`, `serve(open_browser=True)`, clean Ctrl+C). Extra task 17,
added at the user's request and approved in words 2026-10-19: rounded node cards
and wire ends (done; the radius is `card_radius` in the Theme's metrics). Rounded
port markers were tried at the user's request and reverted because they did not
like them. At the user's request the wires were also thickened and then copied
from the Antimony screenshots (colour by source port, thickness, curve), and the
wire curve was changed to stop it hugging a card's edge; details in DESIGN.md.

#### Goal `antimony-theme`: done

Tasks 11 (`Theme`), 12 (the Antimony look; the user accepted it), 13
(`antimony-light`, `serve(theme=...)`) and 14 (categories and the nested menu
with search) are done, and 15 (README credit); detail in DESIGN.md. Task 18 (the card menu) is also done.


#### Extra task, added by the user 2026-10-20

26. **`App` is thread-safe** (approved by the user 2026-10-20). Done: one
    re-entrant lock around every change and snapshot. Detail in DESIGN.md.
25. **No dark flash on the light theme** (approved by the user 2026-10-20). Done:
    the page stays hidden until the first snapshot has set the theme. Detail in
    DESIGN.md.
24. **The add-node menu scrolls** (approved by the user 2026-10-20). Done: flyouts
    are placed against the window, so the tree can scroll. Detail in DESIGN.md.
23. **CI for the Rust crates and the WASM build** (approved by the user
    2026-10-20). Done: `.github/workflows/rust.yml`. Detail in DESIGN.md.
22. **Page theme keys** (approved by the user 2026-10-20 in housekeeping). Done:
    the `page` section, six colours, docs. Detail in DESIGN.md.
21. **FastAPI and NiceGUI examples** (asked by the user 2026-10-20, with the
    page fix and the `examples` group approved in words). Done: `f1_fastapi_host`, `f2_nicegui_host`,
    the websocket address from the page's path. Detail in DESIGN.md.
20. **Port styles** (from the user's sketch, with their answers). Done: the
    `ports` theme section by type and side, with colour and shape. Detail in
    DESIGN.md.
19. **Theme files** (the user chose the option and asked for the docs). Done:
    `serve(theme="my_theme.json")`, `docs/themes.md`, example `e2_theme_file`. Detail in
    DESIGN.md.

#### Goal `canvas-accessibility`: Tier 3, listed and not executed

- Limiting the tree to the focused node's neighbourhood: task 27 stayed under the 50 ms
    budget at 2000 nodes (36 to 42 ms), so it was not needed.
- A recorded VoiceOver session: not available here; steps for the user are in DESIGN.md
    (Results, task 33).
- Multi-select and moving several nodes: no multi-select exists, so it is new behaviour.
- Rebinding shortcuts: a non-goal.

#### Goal `speed-up-frame`: tasks 1 and 2 done, 3 to 6 skipped (2026-10-21)

Profile, 2026-10-21 (a throwaway build that timed each part of `redraw` with
`performance.now()` and turned parts off from a `data-skip` attribute on the canvas;
reverted, not committed). Timing the parts alone misleads (canvas calls are queued and the
cost lands in whichever call flushes), so the table is by ablation: the median redraw with
the part switched off, interleaved, two or three rounds, the instrumented build running
about 0.2 ms above the clean one. Instrumented, 200 nodes: all on 1.73 to 1.80 ms; no grid
1.09 to 1.15 (grid about 0.6 to 0.7, 38%); no links 1.30 to 1.41 (all 190 wires, drawn
twice, only 12 cards in view: 0.4, 24%); no cards 0.69 (cards and the wire overlay about
1.05); no grid, links or cards 0.09 (the rest of the frame). Instrumented, 12 pictures:
all on 1.45 to 1.52; no grid 0.83 to 0.98 (about 0.6, 40%); no cards 0.80 to 0.95; neither
0.33 to 0.35. `sync_fields` took 0.22 ms of the 12-picture frame and 0.04 ms of the
200-node one; `sync_tree` nothing (the tree is rebuilt only when stale). Costs of single
canvas calls in the page: `measureText` 0.43 us, setting the same font 0.39 us, `arc` plus
`fill` 0.16 us, `fillText` 0.36 us, `fillRect` 0.16 us.

Tier 1:

1. Done (2026-10-21, 0.24 ms or 15% on the 200-node page; the Results row in DESIGN.md has the numbers). Draw only the wires that can reach the view. `draw_links` in
    `rust/element-51-web/src/draw.rs` loops over every link of the graph, twice (solid
    under the cards, again over them at the wire opacity); in the 200-node page 190 wires
    are drawn for the 12 cards in view. Skip a link whose box (both anchors, grown by the
    curve's bulge and the line width) does not overlap the view, using `Rect::overlaps` and
    `Rect::grown` that task 3 of the first pass added. Share: 24% of the 200-node frame;
    gain measured by ablation 0.4 ms (the ceiling; wires that cross the view stay); none on
    the 12 pictures (no links) and the chart. Risk low. Cost: about 25 lines and a helper
    in `element-51-core` for the link's box. Verified by native tests on the helper (a link
    inside, crossing with both ends outside, wholly outside on each side) and by comparing
    screenshots of the 200-node page panned to several places; benchmark: `bench_page.js`
    on the `nodes` workload.

Tier 2:

2. Done (2026-10-21, 0.4 ms or 30% on the 12 pictures; accepted by the user although the dot edges differ by at most 27 of 255 in 0.1% of the pixels). Draw the grid's dots as one path with one fill (`grid` in `draw.rs`: now one
    `begin_path`, `arc` and `fill` per dot, about 1,400 dots per frame). Gain measured in the
    ablation build: 12 pictures 1.65 to 1.48 ms (0.17, 10%),
    200 nodes 1.75 to 1.73 to 1.80 (none within the spread). Risk low, 5 lines, no look
    change expected (verify by screenshot). It is the cheapest step toward the 1.0 ms
    budget but does not reach it alone.
3. Skipped at the user's word on 2026-10-21 (DESIGN.md, Rejected approaches): make the grid much cheaper. The grid is 0.6 to 0.7 ms (38 to
    40%) of both pages and the ceiling of any grid change. Options: a pattern fill of a
    small tile (one `fill_rect` of the canvas; the tile is a bitmap scaled by the zoom, so
    the dots get a little soft at some zooms), or a cached bitmap of the grid that only
    helps frames where the view did not change (dragging a node, hover) and not zoom or pan.
    Both change how the dots look, however slightly, so they are not "behaviour unchanged"
    without the user's say. Expected gain at most 0.5 ms (30%), probably less because the
    benchmark measures recording time, not painting.

Tier 3 (listed; the user confirmed skipping 4 to 6 on 2026-10-21, recorded in DESIGN.md under Rejected approaches):

4. Cache text widths (`measure_text`) and skip repeated `set_font` calls in `card` and
    `columns`: about 150 calls a frame at 0.4 us is about 0.06 ms, 4% of the frame, and it
    needs a cache that is invalidated when the theme's fonts change.
5. Draw a card's title bar without the clip (`card`, `save`, `clip`, `restore` per card):
    ablation showed no gain beyond the spread (+0.03 with the grid on, -0.18 with it off),
    so the clip is not the cost.
6. Update the page's value boxes (`sync_fields`) only when their box moved: 0.22 ms of the
    12-picture frame, but zoom and pan move every box every frame, so a benchmark of
    wheel events would not improve.

No test pins the pixels of a frame (the web crate has no tests); the browser-pane
screenshots and the keyboard walk-through are the check for tasks 1 and 2, and the
geometry helper in `element-51-core` gets native tests.

#### Goal `visual-ports`: done

Tasks 34 to 38 are done (DESIGN.md, Results and the spec's task outcomes).

#### Goal `job-nodes`: done

Tasks 1 to 7 are done (DESIGN.md, Results and the spec). Tier 3, listed and not executed: a global
`element_51.report()` (hidden state; the stepper removes most of the need); a series that a report
replaces (no job needs it); status text on the card; keeping results when the page or the server
restarts (not saved, by decision).

#### Goal `browser-tests`: Tier 3, listed and not executed

- Screenshot or pixel comparisons per theme: a non-goal; the pixel check by theme was made by eye
    and the contrast pairs are tested natively.
- The axe-core scan inside the runner: a non-goal (a download of `axe.min.js` and its own result
    format).
- Firefox and WebKit runs: Playwright can, but each is another download and the editor is
    checked in one engine today.
- Touch emulation: belongs to the possible future feature "Touch screen support".
- Retries on a failed row: they would hide a flaky row instead of fixing it.
- Running the four walk-throughs in parallel: saves some seconds at the price of a pool of ports
    and browsers; revisit only if the pre-push run is too slow.
- Running the browser tests in the Stop hook: it would start Chromium after every turn.

#### Tier 3: listed, not executed

- `wasm-opt` size pass on the 706 KB WASM: no size budget was set.
- Binary channel for large data: a non-goal for now.
- Export the graph as Python code: a possible future feature (the user wants it on the list, 2026-10-22).
- Touch screen support (the resize grip and the colour box were never tried on touch): a possible
    future feature (the user wants it on the list, 2026-10-22).
- `wrap-module` Tier 3: sub-menus by kind (trig, bitwise) because numpy gives no machine readable grouping; a name
    prefix option for a clash such as `add`; a test with `scipy.special` (scipy is not a dependency); numpy
    functions that are not ufuncs (a goal of its own, from numpy's `.pyi` stubs).
- Docs prose and README body: not unasked.

### Known problems that were facts or are fixed

- The MNIST example downloads 42.5 MB into `__data__/` the first time `main()` runs; tests never
    download (they use fake files) and every example test runs from an empty temporary folder.
- Without a build, `asgi_app()` fails at start (the `web/` folder is missing);
    the tests avoid this with a fake folder. The workflows ran on GitHub for the
    first time on 2026-10-21 (see the results in DESIGN.md, Results); every push
    from `d871b5b` to `e914dec` passed CI, Docs and Rust and WASM (read 2026-10-21).
    The push `e7a65df` (the property tests, the first run that installs `hypothesis`) passed CI,
    Docs and Rust and WASM, and so did every push after it up to `fe9ea30` (read 2026-10-21 with
    `gh run list --limit 9`).
- `uv build` bundles `src/element_51/web/` only if `tools/build_wasm.py` ran
    first (checked 2026-10-19: the wheel held the WASM). `uv build` itself still
    succeeds without it; `tools/check_wheel.py` (CI runs it; run it by hand before
    publishing) fails when the wheel lacks the browser layer.
- Greyed hints in value boxes use Antimony's sampled `#505050` on `#303030`,
    which is faint. The user may want it lighter (a theme colour, `placeholder`).
- `examples/template.py` is the project template, not an example of the library: it
    imports numpy and creates `__data__`; it sits outside the group folders, so the
    example tests do not load it.
