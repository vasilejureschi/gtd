
```dataviewjs
// 1. Collect all pages
const pages = dv.pages("");

// Buckets: "YYYY-Www" -> count
const buckets = {};

for (const page of pages) {
    const fileDate = dv.date(page.file.mtime);

    for (const t of page.file.tasks) {
        if (!t.completed) continue;

        // completion date if present, else file modified date
        const d = dv.date(t.completion ?? fileDate);
        if (!d) continue;

        const weekYear = d.weekYear ?? d.weekyear ?? d.year;
        const weekNum  = d.weekNumber ?? d.week;
        if (weekYear == null || weekNum == null) continue;

        const key = `${weekYear}-W${String(weekNum).padStart(2, "0")}`;
        buckets[key] = (buckets[key] || 0) + 1;
    }
}

const labels = Object.keys(buckets).sort();
const data   = labels.map(k => buckets[k]);

if (labels.length === 0) {
    dv.paragraph("No completed tasks found.");
} else {
    // 2. Show the data as a table for sanity
    const tableRows = labels.map((lbl, i) => [lbl, data[i]]);
    dv.table(["Week", "Completed"], tableRows);

    // 3. Create a separate div for the chart (no scrolling)
    const chartDiv = this.container.createDiv();
    chartDiv.style.height = "350px";   // adjust to taste
    chartDiv.style.marginTop = "0.75rem";

    const chartData = {
        type: "line",
        data: {
            labels,
            datasets: [
                {
                    label: "Completed tasks per week",
                    data,
                    backgroundColor: "rgba(0, 180, 255, 0.6)",
                    borderColor: "rgba(0, 180, 255, 1)",
                    borderWidth: 1
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    labels: { color: "#dddddd" }
                }
            },
            scales: {
                x: {
                    ticks: { color: "#bbbbbb" },
                    grid: { color: "rgba(255,255,255,0.08)" }
                },
                y: {
                    beginAtZero: true,
                    ticks: { color: "#bbbbbb", precision: 0 },
                    grid: { color: "rgba(255,255,255,0.08)" }
                }
            }
        }
    };

    window.renderChart(chartData, chartDiv);
}

```



