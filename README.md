# Singapore Strait Trade-Flow Monitor

Live ship-tracking dashboard built with Python, Plotly Dash and pandas, using streaming AIS data from Open Waters AIS.

- Live map of ~1,400 vessels around Singapore, coloured by type, tanker load state, speed or traffic density
- Tanker size class and laden/ballast estimate from hull length and reported draught, with indicative cargo afloat
- Eastbound/westbound transit counts at virtual gate lines
- Anchorage congestion and waiting times, STS transfer candidates, bunkering operations, AIS signal gaps

![Uploading ShipTrackingDashboard.png…]()


## Run it
Open `ship_tracking_dashboard.ipynb` in Jupyter, set `CONTACT` in CELL 2, and run all cells. Then open http://127.0.0.1:8050.

Data: Open Waters AIS (ODbL volunteer database), with positions from AISHub contributors and aisstream.io. Cargo volumes are indicative estimates.
