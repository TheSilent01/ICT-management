# ict-defect-dashboard

In-circuit test tells you a board failed. It does not tell you which component
fails most often, whether the process has drifted, or who is meant to fix it.
This does.

![Dashboard](docs/dashboard.png)

Total defects, how many are resolved, the resolution rate, mean time to repair,
the component failing most often, and what is still open.

## What it shows

| View | What it answers |
|---|---|
| Dashboard | How many defects, how many closed, how long they take to close |
| Component analysis | Which component fails, how often, and how reliable it is |
| Statistics | An SPC control chart against the line's own limits, and a Pareto of root causes |
| Workflow | Who owns each defect and what state it is in |
| Upload | A test log in, as CSV, XLS or XLSX |

![Distribution and root causes](docs/analysis.png)

Defects by department, by status, and a Pareto of root causes so the few that
account for most of the failures come first. On the sample data that is cold
solder and missing components, which is what it usually is on a real line.

![Workflow](docs/workflow.png)

Every defect belongs to a department and a person, and carries its state through
to resolution.

## Running it

```bash
git clone https://github.com/nonee01/ict-defect-dashboard.git
cd ict-defect-dashboard
pnpm install        # npm install works too
pnpm dev            # http://localhost:3000
```

`public/sample-defect-data.csv` is a small log to load from the Upload page if
you want to see the views with data in them.

### Required columns

| Column | Meaning |
|---|---|
| `Timestamp` | When the defect was found, `YYYY-MM-DD HH:MM:SS` |
| `Operator` | Who found it |
| `Defect Type` | Cold solder, loose connection, and so on |
| `Component` | The affected part: resistor, capacitor, IC |
| `Pin` | Which pin, where that applies |
| `Comment` | Anything else worth recording |

Reports go out as PDF.

## Built with

Next.js and React, TypeScript, Tailwind and Radix for the interface, Recharts
for the plots, jsPDF for the exports.

## Where it comes from

Work on SMT production lines and AOI systems, where the question was never
"did this board fail" but "which component is costing us the most, and is the
process still in control".

## License

MIT.
