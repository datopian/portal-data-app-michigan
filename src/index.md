---
toc: false
---

```js

import {csv} from "npm:d3"
import {timeParse} from "npm:d3-time-format"
import {format} from "npm:d3-format"
import * as Plot from "npm:@observablehq/plot"

const parse = timeParse("%b-%y")
const yFormatSi = format(".2s")

const laborForceData = await csv("https://blob.datopian.com/resources/425a96ec-b592-4b73-822d-b6e2a833262c/Labor_Force_20250910-HZiBY1.csv", d => ({
  Date: parse(d.Date),
  Labor_Force_MI: +d.Labor_Force_MI
}))

const payrollJobs = await csv("https://blob.datopian.com/resources/08ce5907-b487-4b46-85f5-dbb4a2958c5c/Payroll_Jobs_20250910-WpL9A0.csv", d => ({
  Date: parse(d.Date),
  Payroll_Jobs_MI: +d.Payroll_Jobs_MI,
  Payroll_Jobs_US: +d.Payroll_Jobs_US,
}))

```

<div class="hero">
    <div style="display: flex; gap: 20px; align-items: center;">
        <div>
            <img src="https://data.michigan.gov/api/assets/3679C2EB-7CA2-4552-9079-8ED161E06419?Brand_Block.png" />
        </div>
        <div>
            <h1>
                <span class="main">Michigan</span><br /> 
                <span class="secondary">Open Data App</span>
            </h1>
        </div>
    </div>
    <h2>Explore dashboards, reports and visualizations</h2>
</div>

<div class="grid grid-cols-2" style="grid-auto-rows: 504px;">
  <div class="card">
    ${resize((width) => { 
        return Plot.plot({
          width,
          title: "Labor Force Over Time",
          subtitle: "Source: https://michigan.portaljs.com/@michigan/labor-force",
          y: {label: "Labor Force (MI)", tickFormat: yFormatSi, grid: true},
          marks: [
            Plot.lineY(laborForceData, {
              x: "Date",
              y: "Labor_Force_MI",
              tip: true,
              title: d => `${d.Date.toLocaleDateString("en-US", {month: "short", year: "numeric"})}: ${d.Labor_Force_MI}`
            })
          ]
        })
    })}
  </div>

<div class="card">
    ${resize((width) => { 
        return Plot.plot({
          width,
          title: "Payroll Jobs",
          subtitle: "Source: https://michigan.portaljs.com/@michigan/payroll-jobs",
          y: {label: "Payroll Jobs (MI)", tickFormat: yFormatSi, grid: true},
          marks: [
            Plot.lineY(payrollJobs, {
              x: "Date",
              y: "Payroll_Jobs_MI",
              tip: true,
              title: d => `${d.Date.toLocaleDateString("en-US", {month: "short", year: "numeric"})}: ${d.Payroll_Jobs_MI}`
            })
          ]
        })
    })}
  </div>
</div>

<style>

.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: var(--sans-serif);
  margin: 4rem 0 8rem;
  text-wrap: balance;
  gap: 20px;
}

.hero h1 {
  max-width: none;
  font-size: 14vw;
  font-weight: 900;
  line-height: 1;
}

.hero h1 .main {
  color: #1e7886;
}

.hero h1 .secondary {
  font-size: 28px;
  font-weight: 600;
}

.hero h2 {
  margin: 0;
  max-width: 34em;
  font-size: 20px;
  font-style: initial;
  font-weight: 500;
  line-height: 1.5;
  color: var(--theme-foreground-muted);
}

@media (min-width: 640px) {
  .hero h1 {
    font-size: 36px;
  }
}

</style>
