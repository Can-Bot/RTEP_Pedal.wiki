# S.H.R.E.D. Pedal

Introducing the Smart Harmonising & Real-Time Effects Device (S.H.R.E.D.) Pedal, a.k.a. the "Shreddle", the new modular, accessible, open-source audio effects system!  

**If building the S.H.R.E.D. Pedal, head to the [Getting Started](https://github.com/Can-Bot/RTEP_Pedal/wiki/Getting-Started) page.**

![Purple and Orange Gradient Synthwave Instagram Post Feed (2)](https://github.com/user-attachments/assets/88356f71-0038-455c-878e-24e934761fe9)


## What is the S.H.R.E.D. Pedal?

The S.H.R.E.D. Pedal is a modular audio processing system designed as a compact musical pedal. It applies real-time digital signal processing (DSP) to incoming audio and applies audio effects such as generating harmonised output (e.g., pitch-shifting and polyphonic intervals). Designed for musicians, the device runs on a Raspberry Pi 4/5 and is implemented in C++11 using event-driven, object-oriented, multi-threaded programming.

## Project Objectives

* Implement a real-time embedded system using C++11 and Linux.
* Use object-oriented programming with SOLID-compliant modular classes.
* Build a complete DSP audio pipeline for pitch-detection and harmonisation.
* Integrate low-latency I/O using blocking threads and callbacks.
* Provide a professional user interface with physical controls and display.
* Document and promote the system publicly via GitHub and social media.

## Architecture

The S.H.R.E.D. Pedal uses HAT+ compliant hardware design to allow for further expandability and adaptability.

The software architecture of the S.H.R.E.D. Pedal makes use of object-oriented design practises and design patterns to allow for further expansion

More details on the architecture of the S.H.R.E.D. Pedal can be found in the [Architecture] page

## Development Timeline


Milestone | Date | Status
-- | -- | --
Initial pitch | 5 Feb 2025 | ✅ Done
Mid-term prototype | March 2025 | ✅ Done
Final GitHub release | 21 Apr 2025 | ✅ Done
Public demo day | ~23 Apr 2025 | ⏳ Upcoming

## Team 32

Member | Role | Programme
-- | -- | --
Djan Tanova | Systems Architect | ESE
Harvey McBurney | Hardware, ALSA & CODEC Config | EwM
Alex Lake | DSP & Harmoniser | ESE
Nicolas Viale | PCB, Hardware, & UI Logic | EwM
Murray McGinley | Display & UX I/O | EwM

## Public Relations

If you are interested in trying out the Shreddle for yourself, you'll have to check out our social media channel! We're always happy to communicate with potential users.

<a href="https://www.instagram.com/p/DIq__B7N3gi/" target="_blank">Check out our demo on instagram!</a>

<a href="https://www.instagram.com/p/DItsbQwN1nq/" target="_blank">Check out some of our Shreddle Soundscapes!</a>



<a href="https://medium.com/@alexander.lake29/using-alsa-and-signalsmith-stretch-for-real-time-harmonisation-cd90e8974c74">Also have a read of our medium blog on Alsa and Signalsmith Harmonisers!</a>


Our channel has ammassed a small following, with all of our posts so far reaching into the hundreds of views, with well over a thousand views in total. The account was shared with friends, but has also been viewed by hundreds of people who we did not know before, demonstrating the product's wide appeal.




## Summary 

The Real-Time Harmoniser exemplifies a professional-grade embedded system project, meeting all ENG5220 marking criteria:

* ✅ Original product idea with real musical utility.
* ✅ Event-driven, real-time coding using C++11 on Linux.
* ✅ Modular OOP design with tested, documented classes.
* ✅ Robust Git/GitHub use including CI, testing and branching.
* ✅ Public engagement through videos, social media, and licensing.
