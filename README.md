# TS Analyzer

![TS Analyzer transponder scanner with scan progress and locked transponders with their channels (lab copy, invented data)](assets/ts-analyzer-scanner-desktop.png)

I am interested in satellite feeds and in analysing streams, not in watching television. I wanted my own application for looking inside transport streams.

When a stream looks unstable, it can be the reception, the tuning, errors on the way or what is inside it. TS Analyzer puts all those checks on one page in the browser: you choose a satellite source, look at the stream that arrives and keep what you found.

It does not mix up two different things. A stream that arrives does not yet mean that the reception is good, so the two are measured separately, and when a measurement is not available, the app says so.

> **About the screenshots:** they come from a lab copy filled with invented transponders, channels and measurements, because the real data is private. The app itself is fully working and deployed on my own server with a real satellite receiver.

## Tech stack

| Layer | Technologies |
|---|---|
| Core stack | Rust; Python; FastAPI; JavaScript; HTML; CSS |

## Sources and scan setup

First you need something to look at. The app can find a SAT>IP receiver on its own, or you choose one by hand, and then you set up the satellite positions. Typing in frequencies one by one is no fun, so tuning lists can be downloaded or imported from a file.

You can scan everything or try just one transponder. While it runs, you see how far it is, where it got a lock and which channel names it has decoded. You can stop it whenever you want, and if you close the page and come back, the progress of the scan is still there.

All the tuning entries are in one table that you can search and filter: frequency, polarization, symbol rate and satellite position together, so two similar entries do not get mixed up.

![TS Analyzer transponder table with frequency, polarization, symbol rate and satellite position (lab copy, invented data)](assets/ts-analyzer-transponder-workspace.png)

## Scan results

What the scan found stays here: transponders, television services and radio services. Filter by position or by channel and you do not have to read every row. When the stream carries programme information, you see it too. When it does not, the app does not make up any names.

You can save the results, load them again, edit them and export them as JSON. And when something catches your eye, you go from the result straight to a closer look at the stream without typing the tuning again.

![TS Analyzer results with scanned transponders, television services and radio services (lab copy, invented data)](assets/ts-analyzer-results-workspace.png)

## Transport stream

![TS Analyzer transport analysis with bitrate history, receiver measurements, services and PIDs (lab copy, invented data)](assets/ts-analyzer-transport-analysis.png)

Here you look inside the stream. Bitrate, active PIDs, continuity errors and timing are on one page. The PID table shows what is really coming in, video, audio, signalling and other data, and the names of services and programmes help you understand what belongs to what. The bitrate is drawn live. You can zoom and move in it and jump back to now, so a short change does not get lost.

There are two ways in. On an Enigma2 receiver, **Analyze current TV** looks at the programme you are watching and does not switch the channel. If you change the channel yourself, the analysis stops until you start it again. The SAT>IP input looks at the transponder you choose. How many services and PIDs there are to analyse depends on what the receiver really sends.

The timing of the PCR is labelled as the time of arrival, so that nobody takes it for the quality of the signal.

## Reception

When the picture breaks up, is it the dish or the stream? If the receiver gives its RF measurements, you see strength, SNR and errors next to the readings from the stream, and you know on which side to look.

Each measurement stands on its own. When SNR is missing, you still see the strength, and packets coming in do not mean that there is a lock. No signal, no input or an engine that is not running are shown as what they are. Old values never stay on the screen as if they were live.

## Constellation

If you have measuring equipment that can supply I/Q samples, the app draws the constellation from them and shows how many samples there are, the average I and Q and the RMS amplitude. Without such a source it says that the input is missing and the values stay empty. An ordinary stream from SatPI does not contain this data, and the app does not draw a nice picture that only pretends to be a signal.

## Window sizes

The menu and the receiver controls fold away when you need more room for the measurements. The page fits a desktop, a tablet and a narrow window. When a table would be too wide, its rows turn into labelled blocks and no field gets lost.

On a narrow screen the state of the reception and the tuning are on top and the details of the stream below. Every PID keeps its type, name, bitrate and number of errors.

<img src="assets/ts-analyzer-analyzer-mobile.png" alt="TS Analyzer status and receiver measurements on a narrow screen (lab copy, invented data)" width="390">

In the settings you choose where the analyzer takes its input from. A DVB card in the computer is not supported yet, and the app tells you so directly.

![TS Analyzer input and analysis settings (lab copy, invented data)](assets/ts-analyzer-settings-workspace.png)

---

Private code: [ts-analyzer](https://github.com/logicencoder/ts-analyzer)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
