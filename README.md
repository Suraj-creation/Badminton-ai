<p align="center">
  <img src="docs/readme/project-art.webp" alt="Shuttlecock trajectory crossing a court replay frame" width="220">
</p>

<h1 align="center">Badminton VisionAI</h1>

<p align="center"><strong>Turn match footage into a replay with trackable rallies, court positions, and shot events.</strong></p>

The Python pipeline estimates court geometry, follows players and the shuttle across frames, and extracts shot events. A separate Streamlit dashboard reads the exported match records for replay, court exploration, and coach reports.

## See the pipeline and its output

[Video processing](app.py) calls the [court](tracking/court_detection/court_detection.py), [shuttle tracking](tracking/shuttle_tracking/predict.py), and [shot detection](shot_detection/detector.py) modules. The [sample shot events](data/json/shot_events.json) are the bridge from per-frame predictions to match analysis. See the [tracking preview](demos/badminton-visionAI_01.gif) and [analytics preview](demos/badminton-visionAI_02.gif).

## Open the dashboard

```sh
python -m pip install -r requirements.web.txt
python -m streamlit run web.py
```

For a full video-processing run, use the [model setup, pipeline commands, and two-container instructions](https://github.com/Suraj-creation/Badminton-ai/blob/a17e47251b971aa7fda6d60d0424ffb3887030b6/README.md). The vision pipeline has separate dependencies from the dashboard.

## Author

Project repository maintained by [Suraj Kumar](https://github.com/Suraj-creation). See the [project license](LICENSE.txt) and [model references](docs/model_docs.md) for original sources and terms.

## License

See the [repository license](LICENSE.txt).
