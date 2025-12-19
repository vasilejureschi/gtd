```dataviewjs

function weekKey(d) {
    if (!d) return null;
    const weekYear = d.weekYear ?? d.weekyear ?? d.year;
    const weekNum  = d.weekNumber ?? d.week;
    if (weekYear == null || weekNum == null) return null;
    return `${weekYear}-W${String(weekNum).padStart(2, "0")}`;
}

// limit to a folder if you want, e.g. '"10_Projects"'
const pages = dv.pages("");

const createdBuckets   = {};
const completedBuckets = {};

for (const page of pages) {
    const fileDate = dv.date(page.file.mtime);

    for (const t of page.file.tasks) {
        // created
        const createdDate = dv.date(t.created ?? fileDate);
        const ck = weekKey(createdDate);
        if (ck) createdBuckets[ck] = (createdBuckets[ck] || 0) + 1;

        // completed
        if (t.completed) {
            const compDate = dv.date(t.completion ?? fileDate);
            const wk = weekKey(compDate);
            if (wk) completedBuckets[wk] = (completedBuckets[wk] || 0) + 1;
        }
    }
}

// all weeks we’ve seen in either bucket
const allKeys = Array.from(new Set([
    ...Object.keys(createdBuckets),
    ...Object.keys(completedBuckets)
])).sort();

// keep only last 12 weeks (adjust if you want)
const keep = 12;
const labels = allKeys.slice(-keep);
const createdData   = labels.map(k => createdBuckets[k]   ?? 0);
const completedData = labels.map(k => completedBuckets[k] ?? 0);

if (labels.length === 0) {
    dv.paragraph("No tasks with created/completed dates.");
} else {
    // sanity table
    const tableRows = labels.map((lbl, i) => [
        lbl,
        createdData[i],
        completedData[i]
    ]);
    dv.table(["Week", "Created", "Completed"], tableRows);

    // chart container
    const chartDiv = this.container.createDiv();
    chartDiv.style.height = "350px";
    chartDiv.style.marginTop = "0.75rem";

    const chartData = {
        type: "line",
        data: {
            labels,
            datasets: [
                {
                    label: "Created",
                    data: createdData,
                    borderColor: "rgba(255, 140, 0, 1)",
                    backgroundColor: "rgba(255, 140, 0, 0.2)",
                    tension: 0.2
                },
                {
                    label: "Completed",
                    data: completedData,
                    borderColor: "rgba(0, 180, 255, 1)",
                    backgroundColor: "rgba(0, 180, 255, 0.2)",
                    tension: 0.2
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
