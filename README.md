# 🧪 modbench - Test Modbus Devices Without Any Code

[![Download modbench](https://img.shields.io/badge/Download-modbench-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/awththunder/modbench)

modbench is a free desktop application that lets you talk to industrial equipment — PLCs, sensors, power meters, drives, and controllers — from your own computer. Instead of hiring a programmer to write a test script, you open modbench, type in the address of the device, and start reading and writing values within minutes.

It works with both Modbus TCP (devices connected over your network cable or Wi-Fi) and Modbus RTU (devices connected with a serial cable or USB adapter). You can watch live register values, change settings, and import existing device maps so you never have to memorize register numbers again.

Built for technicians, integrators, and plant engineers who need answers fast — not for people who want to write software.

## 📥 Download modbench

Visit this link to download the application:

**https://github.com/awththunder/modbench**

That is the only step. Open the page, download the application, and you are ready to begin.

## 🧭 What modbench Does

Modbus is a very old, very simple way for machines to talk to each other. Almost every industrial device speaks it. The problem is that most Modbus tools are either command-line utilities built for developers or expensive software bundled with a specific brand of hardware.

modbench sits in the middle. It gives you a clean, visual window where you can:

- Point at a device by IP address and port, or by serial port and baud rate.
- Read blocks of holding registers, input registers, coils, and discrete inputs.
- Write a single value or a whole block back to the device.
- Watch values refresh continuously so you can see what changes when you flip a switch or open a valve.
- Load a .mbmap device map so register addresses appear with real names like "Tank Level" or "Motor Speed" instead of "40017".

Everything happens in one window. No scripts, no config files to hand-edit, no terminal.

## ✨ Key Features

**Two connection types in one tool.** Modbus TCP for anything with an Ethernet port, Modbus RTU for serial devices. You do not need two programs.

**Serial port discovery.** Plug in a USB-to-RS485 adapter and modbench lists the available serial ports so you can pick one from a dropdown rather than guessing COM numbers.

**Register debugging that shows its work.** Every request and response is visible. If a device ignores you, you can see exactly what was sent and what came back — or that nothing came back at all.

**Device map import.** Load a .mbmap file describing your device and the register list becomes readable. Share maps with colleagues so everyone uses identical addresses.

**Cross-platform.** The same application runs on Windows, macOS, and Linux. Your project and device maps travel with you.

**Built-in assistant support.** modbench includes an MCP server, which lets AI assistants and other automation tools query your bench setup in a structured way — useful if you later want to script repetitive checks.

**Free to use.** No license key, no trial timer, no account required.

## 🔌 Connecting to Your First Device

Open modbench and you will see a connection panel. Choose the tab that matches your hardware.

For a network device (Modbus TCP), you need three pieces of information, all of which should be on a label on the device or in its manual:

1. The IP address, for example 192.168.1.50
2. The TCP port, almost always 502
3. The Unit ID, also called Slave ID — commonly 1, but check the manual

Enter those, press Connect, and modbench will attempt to open a session. If the indicator turns green, you are talking to the device.

For a serial device (Modbus RTU), you need:

1. The serial port — pick it from the list
2. The baud rate — 9600 and 19200 are the most common
3. The parity setting — usually None or Even
4. The stop bits — usually 1
5. The Unit ID

If you are unsure about the serial settings, the device manual will always state them. Getting the baud rate wrong is the single most common reason a serial connection fails, and it produces no error message at all — just silence.

## 🗺️ Importing a .mbmap Device Map

A .mbmap file is a plain description of a device's register layout: which addresses hold which values, what units they use, and what they are called.

To use one, open the device map area in modbench and point it at the .mbmap file on your computer. The register list will reload with friendly names. From that point on, when you browse holding registers you will see labels like:

- Temperature — 40001
- Pressure — 40002
- Pump Status — 40010
- Setpoint — 40100

You can still switch back to raw addresses at any time, which is helpful when a map is out of date and you need to confirm what the device actually reports.

If you build a map for a device that is not in your collection yet, you can share the file with anyone else using modbench. Because it is a simple text-based format, it is easy to keep in a shared folder alongside your other commissioning documents.

## 📊 Reading and Writing Registers

The register view is where most of your time will be spent.

**Reading.** Choose a register type, enter a starting address and a quantity, and press Read. Results appear in a table. Turn on polling to refresh them automatically — set an interval of one second for most devices and slower for anything on a constrained serial link.

**Writing.** Select a cell, type the new value, and confirm. modbench sends the write and immediately re-reads so you can confirm the device accepted it. Writing to the wrong register can change a device's behavior, so double-check the address against the manual before you commit a value.

**Coils and discrete inputs.** These are the simple on/off signals. Coils are read and written; discrete inputs are read-only. They are shown as clear on/off states rather than numbers.

## 🧠 Modbus Terms in Plain English

**Register** — a numbered slot inside the device holding one value. Think of it as a row in a spreadsheet.

**Holding register** — a slot you can read and usually write to. Settings live here.

**Input register** — a slot you can only read. Live measurements usually live here.

**Coil** — a single on/off switch you can control.

**Discrete input** — a single on/off signal you can only observe, like a door sensor.

**Unit ID / Slave ID** — the device's number on the line. On a serial bus with several devices, each one needs a different number.

**Address offset** — some documentation counts from 0, some from 1. If you read the wrong value, try shifting your address by one.

## 🛠️ Common Problems and Quick Fixes

**Connection times out on TCP.** Confirm the IP address by pinging it from a command prompt. Check that port 502 is not blocked by a firewall. Make sure nothing else on your computer is already connected to that device — some devices allow only one connection at a time.

**Serial connection opens but never gets a reply.** Check baud rate and parity first. Then check wiring: A to A, B to B, and ground connected. Reversed A and B is extremely common and produces total silence.

**Values look wrong or scrambled.** The device may store a number across two registers, or use a different byte order. Try the word-order and byte-order options in the register view until the value matches what the device's own display shows.

**Reads work but writes fail.** Many devices require a specific unlock register to be written first, or reject writes while a physical switch is in a "run" position. Check the manual for a write-protect step.

**Everything worked yesterday and nothing works today.** Another person or system may have taken the IP address, or a coworker may have left a session connected. Restart the device if it is safe to do so.

## 💡 Tips for Reliable Testing

- Keep a written note of the register addresses you confirmed. It saves hours on the next visit.
- Read before you write, every single time. Confirming that an address holds what you expect prevents expensive mistakes.
- Use slow polling intervals on serial links. Flooding a slow device with requests causes timeouts that look like faults.
- Save a .mbmap for every device model you commission. Your future self will thank you.
- Test on a bench, not on a live line, whenever the equipment allows it.

## ❓ Frequently Asked Questions

**Do I need to install anything else?** No. modbench is a single desktop application.

**Does it cost anything?** No. It is free.

**Can I use it on a laptop at a customer site?** Yes. That is exactly what it is designed for.

**Will it work with my brand of PLC?** If the device speaks standard Modbus TCP or Modbus RTU, yes. Brand does not matter.

**Can I break a device with it?** Writing incorrect values can change how a device behaves. Always read first, confirm addresses in the manual, and avoid writing to live production equipment unless you are authorized to do so.

**Does it work without internet access?** The application itself runs locally. You only need a network connection to reach a TCP device.

## 🤝 Free and Open

modbench is free software published openly. You can download it, use it at work, use it at home, and share it with colleagues. Feedback and device map contributions make it better for everyone.

Keywords: modbench, modbus client, modbus tcp, modbus rtu, modbus master, register debugging, device testing, mbmap, plc, scada, industrial automation, iiot, serial port, desktop app, free modbus tool, cross-platform, tauri, svelte, mcp server