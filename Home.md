## Usage

You can use the library by adding NuGet package (not published yet) into you F# project.

Then you can create several plots (e.g. [polyline](Polyline)) in F# and combine them into a [chart](Chart).

A [chart](Chart) can be transformed into HTML chunk that you can embed somewhere in your HTML page.
To get the embeddable HTML chunk use `Chart.toHTML: chart -> string` function.

After injection into your page generated HTML is not a chart yet. It is just a set of DIVs that can be transformed into the chart.
To do it you need to load the [Interactive Data Display JavaScript (IDD) library](https://github.com/predictionmachines/InteractiveDataDisplay) in some way. It can be `<script src=... />` references, RequireJS module import, WebPack or any other approach depending on your needs.
Anything that makes `InteractiveDataDisplay` JavaScript variable available will work.

An example of IDD library loading can be seen in the code repository: Demo.Net project, template.html file.

After the IDD is loaded you need to call the following code

```JS
  $(".fsharp-idd").each(function(index) {
       InteractiveDataDisplay.asPlot($(this));
  })
```

This code finds all of the chart DIVs in the page and transforms them into the real IDD charts.

That's it! You have charts on your page.