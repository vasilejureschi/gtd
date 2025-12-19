```dataviewjs
// cut-off: last 30 days
const today  = dv.date("today");
const cutoff = today.plus({ days: -30 });

// limit to your projects folder if you want:
const pages = dv.pages('"10_Projects"');

const buckets = {};   // Area -> count

for (const page of pages) {
    const area = page.Area ?? "No Area";
    const fileDate = dv.date(page.file.mtime);

    for (const t of page.file.tasks) {
        if (!t.completed) continue;

        const d = dv.date(t.completion ?? fileDate);
        if (!d) continue;

        if (d.toMillis() < cutoff.toMillis()) continue;

        buckets[area] = (buckets[area] || 0) + 1;
    }
}

const labels = Object.keys(buckets).sort();
const data   = labels.map(k => buckets[k]);

if (labels.length === 0) {
    dv.paragraph("No completed tasks in the last 30 days.");
} else {
    const tableRows = labels.map((lbl, i) => [lbl, data[i]]);
    dv.table(["Area", "Completed (30d)"], tableRows);

    const chartDiv = this.container.createDiv();
    chartDiv.style.height = "350px";
    chartDiv.style.marginTop = "0.75rem";

    const chartData = {
        type: "bar",
        data: {
            labels,
            datasets: [
                {
                    label: "Completed tasks (last 30 days)",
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
                legend: { labels: { color: "#dddddd" } }
            },
            scales: {
                x: { ticks: { color: "#bbbbbb" },
                     grid: { color: "rgba(255,255,255,0.08)" } },
                y: { beginAtZero: true,
                     ticks: { color: "#bbbbbb", precision: 0 },
                     grid: { color: "rgba(255,255,255,0.08)" } }
            }
        }
    };

    window.renderChart(chartData, chartDiv);
}

```