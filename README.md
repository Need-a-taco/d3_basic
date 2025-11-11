# 🍞 Sandwich Prices Bar Chart (D3.js)

This project visualizes sandwich data from a CSV file using **D3.js**.  
Each bar represents a sandwich, colored by taste and sized by price.

---

## 📊 Overview

The script loads data from `sandwiches.csv` and creates a bar chart showing sandwich prices.

- **Green bars** → sandwiches marked as `"yum"`.
- **Red bars** → all other sandwiches.
- Bar **height** → sandwich price.
- Bar **labels** → sandwich name.

---

## 🧠 How It Works

1. **Load the data**
```
d3.csv("../data/sandwiches.csv").then((data) => { ... });
```


2. **Set up the SVG canvas and some useful dimension variables**
```
const svg = d3.select("svg");
const width = 500;
const height = 300;

const margin = { top: 20, right: 20, bottom: 50, left: 50 };
const innerWidth = width - margin.left - margin.right;
const innerHeight = height - margin.top - margin.bottom;
```

3.**Create scales for our axes.**
```
const xScale = d3.scaleBand()
    .domain(d3.range(data.length))
    .range([0, innerWidth])
    .padding(0.5);

const yScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => parseFloat(d.price))])
    .range([innerHeight, 0]);
```

**Then add a chart object.**
```
const chart = svg.append("g")
    .attr("transform", `translate(${margin.left}, ${margin.top})`);
```


4.**Draw the Scales**
```
chart.append("g")
    .attr("transform", `translate(0, ${innerHeight})`)
    .call(d3.axisBottom(xScale))
    .selectAll("text")
    .attr("transform", "rotate(-40)")
    .style("text-anchor", "end")
    .style("font-size", "10px");

chart.append("g")
    .call(d3.axisLeft(yScale))
    .selectAll("text")
    .style("font-size", "10px");
```

5.**Draw the bars and their labels**
```
chart.selectAll(".bar")
        .data(data)
        .enter()
        .append("rect")
        .attr("class", "bar")
        .attr("x", (d, i) => xScale(i))
        .attr("y", d => yScale(parseFloat(d.price)))
        .attr("width", xScale.bandwidth())
        .attr("height", d => innerHeight - yScale(parseFloat(d.price)))
        .attr("fill", d => (d.taste == "yum" ? "green" : "red"))
        .attr("stroke", "black")
        .attr("stroke-width", 2);
  
chart.selectAll(".bar-label")
    .data(data)
    .enter()
    .append("text")
    .attr("class", "bar-label")
    .attr("x", (d, i) => xScale(i) + xScale.bandwidth() / 2)
    .attr("y", d => yScale(parseFloat(d.price)) - 5)
    .attr("text-anchor", "middle")
    .text(d => d.name || d.size)
    .attr("font-size", "10px");
```
