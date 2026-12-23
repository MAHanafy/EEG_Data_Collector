# EEG Data Collector

A Python desktop application for recording motor imagery EEG sessions with an OpenBCI Cyton Daisy board (16 channels). Each recording is saved as an `.npz` file with the EEG signal, the task labels, and timestamps.

## Install
```bash
pip install -r requirements.txt
```

## Run
Connect the OpenBCI dongle, then start the application:
```bash
python main.py
```

The session settings (subject, run number, number of cues, and the plan, task, and rest times) are stored in `exp3_config.json`. Filter settings are in `filter.json`.

## Repository structure
- `main.py`: starts the application
- `gui/`: windows for the signals and the motor imagery experiment
- `utils/`: device connections, filters, and data streaming
- `tools/`: helper scripts
- `sdk/`: Vernier sensor files
- `data/`: recorded sessions

## Related repositories
- Dataset: https://github.com/MAHanafy/EEG_dataset_H_F
- Analysis code: https://github.com/MAHanafy/Motor_Imagery_WS_CS_P

For questions, please open an issue.
