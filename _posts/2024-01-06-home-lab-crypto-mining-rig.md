---
title: "Home Lab: Running a GPU Crypto Mining Rig"
date: 2024-01-06 12:00:00 -0500
categories: [Homelab, Hardware]
tags: [homelab, gpu, mining, hardware, bitcoin, nicehash, power]
description: How I built and ran a four-GPU mining rig on Windows, with the hardware list, my GPU tuning settings, and the math behind power use and electricity costs.
---

I built a mining rig with four NVIDIA graphics cards: three RTX 3070s and one RTX 3080. I ran it on Windows with NiceHash, where buyers rented my GPUs' computing power and I got paid in Bitcoin. This is the hardware I used, how I put it together, and the settings I recorded for each card.

![Illustration of a pickaxe with Bitcoin and Ethereum symbols](/assets/img/posts/mining-rig/01-crypto-mining-illustration.png)
*Crypto mining trades electricity and computing power for newly issued coins.*

> **2026 note:** Ethereum stopped using mining on **September 15, 2022**, when it moved to proof-of-stake. Instead of miners competing to add blocks, validators lock up ETH as collateral and take turns proposing and checking blocks. NiceHash moved QuickMiner's default algorithm from Ethereum's DaggerHashimoto to Ethereum Classic's ETChash at that point. That change had already happened when I published the original write-up in January 2024. The GPU settings below are a record of my earlier setup, so check current numbers before spending money on a rig like this.
{: .prompt-warning }

> **Summary**
>
> - **What I built:** an open-frame mining rig with four NVIDIA GPUs, running Windows and NiceHash.
> - **How I tuned it:** recorded a separate power, clock, and fan profile for each GPU model.
> - **What I learned:** running machines around the clock means watching power, temperature, and stability, along with costs.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Hardware assembly:** built a four-GPU rig with PCIe risers, a modular power supply, and open-frame cooling.
> - **Windows setup:** installed Windows and NVIDIA drivers and confirmed all four GPUs appeared in Device Manager.
> - **Performance tuning:** recorded different power limits and clock settings for the RTX 3070s and RTX 3080.
> - **System maintenance:** cleaned the rig monthly and tracked hashrate, temperature, and power.
> - **Cost analysis:** converted GPU power draw into monthly kWh and compared estimated electricity costs with mining revenue.
{: .prompt-tip }

## Why this lab

A mining rig is a good way to learn what happens when hardware runs at a steady load around the clock. You have to size the power supply, connect several GPUs, keep them cool, and watch for faults. The same skills carry over to running servers and GPU machines. They're also useful in security work. Attackers install hidden miners on compromised machines, which is called cryptojacking, and a sudden jump in CPU or GPU use is one of the things a defender looks for.

## What you'll learn

- How hashing and proof-of-work let a network agree on new blocks
- Why GPUs are faster than CPUs at repeating the same calculation
- How to assemble a multi-GPU rig with risers and a modular power supply
- How NiceHash connects a mining rig to buyers and pays out in Bitcoin
- How to balance hashrate, power draw, and temperature
- How to estimate electricity cost and decide whether mining pays

## Key concepts

### Hashing

A **hash function** takes any input and produces a fixed-length output. SHA-256 always gives you 256 bits, usually written as 64 hexadecimal characters. The same input always gives the same hash, but changing even one character gives a completely different result. You can't work backward from the hash to find an input that produces it.

```console
user@lab:~$ python3 -q
>>> import hashlib
>>> hashlib.sha256(b'block-data:0').hexdigest()
'4b8f156430c5cb5543124a660506455272313c892def52cf5fe740209572394f'
>>> hashlib.sha256(b'block-data:1').hexdigest()
'42bdd5c061895420a21e857575546a4d7422567bd922e97a5d52bcf16c98898c'
>>> hashlib.sha256(b'block-data:44508').hexdigest()
'0000d68a1001412dd5e2f77add04fae2ce3c0cae128c915f52db50a2c8f10961'
>>> exit()
```
{: .nolineno }

### Mining and proof-of-work

A **blockchain** is a shared record of transactions, grouped into blocks. In **proof-of-work**, miners collect pending transactions into a candidate block and hash it over and over. Each guess changes a number called a **nonce**. If the resulting hash is below the network's target, the block meets the difficulty requirement, and the miner can earn new coins plus transaction fees.

Take the toy example above and say a valid hash has to start with four zeros. Nonces 0 and 1 fail. Nonce 44508 works, and anyone can check that with a single hash. Finding it took thousands of guesses. Each hex character has 16 possible values, so four leading zeros show up about once every 16⁴ = 65,536 guesses.

The network adjusts this **difficulty** to keep blocks arriving at a steady pace. Bitcoin aims for one block about every 10 minutes. If more miners join, difficulty goes up, and each miner gets a smaller share of the rewards.

### Hashrate

**Hashrate** is how many guesses a miner makes per second. One MH/s is one million hashes per second. The middle of my recorded ranges is about 59 MH/s for an RTX 3070 and 93.5 MH/s for the RTX 3080:

```text
3 × 59 MH/s   = 177 MH/s
1 × 93.5 MH/s =  93.5 MH/s
Total         ≈ 270.5 MH/s
```

Only compare hashrates for the same algorithm. Bitcoin hashes each block header twice with SHA-256, while Ethereum's old Ethash algorithm depended heavily on GPU memory.

### GPUs vs CPUs

A CPU has a small number of fast cores that are good at switching between different tasks. My rig's Intel Core i3-9100 has four cores. A GPU has thousands of simpler processing units that run the same kind of operation on lots of data at once.

Mining fits a GPU because each nonce can be tested independently. If one worker checks nonces 1 through 1,000 and another checks 1,001 through 2,000, neither has to wait for the other. It's like ten people checking lottery numbers instead of one. That's why my rig only needs a basic CPU to run the operating system and feed work to the GPUs.

There's hardware even more specialized than a GPU. An **ASIC** is a chip built for one mining algorithm.

I used NiceHash, a marketplace where buyers rent computing power for mining. My GPUs ran an Ethereum-style algorithm such as DaggerHashimoto/Ethash, which matches the hashrates I recorded. Buyers rented that hashpower for their own mining, and NiceHash paid me in Bitcoin. That's why I captioned the photo below "mining bitcoin in 2021," even though the cards weren't running Bitcoin's SHA-256 algorithm.

![Four graphics cards mounted on an open aluminum mining rig](/assets/img/posts/mining-rig/02-mining-rig-2021.png)
*The rig in 2021, when NiceHash was paying me in Bitcoin. The open frame spaces the cards apart, and a wall meter sits beside it.*

### Power draw and efficiency

**Watts (W)** measure how much power something uses at a given moment. Electric companies bill by **kilowatt-hours (kWh)**, which account for time. One kilowatt running for one hour is one kWh.

**Efficiency** tells you how much work you get per watt. I didn't record separate wattage readings, so I worked these out from my hashrate and efficiency numbers. The RTX 3070 was more efficient. The RTX 3080 was faster, but it used more power for each hash.

```console
user@lab:~$ python3 -q
>>> gpu_3070 = 59_000 / 530
>>> gpu_3080 = 93_500 / 437.5
>>> watts = 3 * gpu_3070 + gpu_3080
>>> print(round(gpu_3070, 1), round(gpu_3080, 1), round(watts, 1))
111.3 213.7 547.7
>>> kwh = watts * 24 * 30 / 1000
>>> print(round(kwh, 1), round(kwh * 0.15, 2))
394.3 59.15
>>> exit()
```
{: .nolineno }

**Estimated cost:** This calculation uses an example electricity rate of $0.15 per kWh, not my actual bill or a measured reading. Use the rate from your own bill. This estimate also leaves out the CPU, motherboard, fans, and losses inside the power supply, so a meter at the wall will read higher. For comparison, NVIDIA's reference ratings are 220 W for an RTX 3070 and 320 W for an RTX 3080, or 980 W for these four cards combined.

To find profit:

```text
profit = value of NiceHash's BTC earnings - fees - electricity cost
```

For a hypothetical day, say the rig earned $3.00 worth of BTC before a 2% NiceHash fee. The GPUs would use an estimated 13.1 kWh that day, costing $1.97 at $0.15. That would leave $3.00 - $0.06 - $1.97 = $0.97, before counting what the hardware cost. If daily revenue dropped below about $2.00, the rig would lose money.

> **2026 note:** GPU mining still exists for some smaller coins, but there are fewer options. Kaspa, for example, attracted a lot of GPU miners and then became dominated by ASICs in 2023. Profit depends on the coin price, network difficulty, and your electricity rate. Check a calculator like [WhatToMine](https://whattomine.com/) with your own rate before buying parts.
{: .prompt-warning }

### Risers and power supplies

GPUs normally plug straight into a **PCIe** slot on the motherboard. Gaming cards are often two or three slots thick, so four of them won't fit side by side on a normal board. A **riser** moves each card away from the board. A small card plugs into the motherboard, and a cable carries the PCIe signal to the riser holding the GPU. These cables look like USB cables, but don't plug them into a USB port. Mining sends relatively little data between the CPU and GPU, so the single PCIe lane on these risers is enough.

The **power supply unit (PSU)** converts AC power from the wall into the DC power the components use, mostly 12 V for GPUs. A fully modular PSU lets you attach only the cables you need. Use only cables made for that PSU, because the wiring on the PSU side differs between models.

Each card gets some power through its riser and the rest through its own PCIe power cables. By the PCIe spec, a slot provides up to 75 W, a 6-pin power connector up to 75 W, and an 8-pin connector up to 150 W. A splitter doesn't add capacity. If two plugs share one cable, they share that cable's limit.

An 80+ Platinum rating describes how efficiently the PSU converts power. It doesn't change the 1,200 W maximum.

### Mining software, operating systems, and pools

You can run mining software on Windows or Linux, or use a dedicated **mining OS** such as Hive OS, which is built for mining and includes a web dashboard. I used Windows.

The mining software usually connects to a **pool** with the Stratum protocol. A pool combines the hashrate of many miners. Solo mining is like buying a few lottery tickets: you rarely win, but the prize is all yours. In a pool, miners submit **shares**, which are hashes that meet an easier target. Shares prove how much work each miner did.

If you mine directly with a pool and contribute 1% of its hashrate, you'd expect roughly 1% of its rewards over time, minus its fee.

With NiceHash, the buyer chooses the coin and the pool. NiceHash sends your GPUs that buyer's work and pays you in BTC for each valid share, minus a service fee. You don't need to choose a pool or enter a pool URL yourself. The mining software only needs your public mining address to credit your earnings. It never needs a private key or recovery phrase.

### Thermals

Almost all the electricity a rig uses ends up as heat in the room. When a GPU gets too hot, it lowers its clock speed to protect itself. That's **thermal throttling**, and it lowers the hashrate.

The temperature most tools show first is usually the GPU core. Memory chips can run hotter than the core, especially on memory-heavy algorithms like Ethash. An open frame keeps the cards apart so each one can pull in cooler air.

## Hardware

| Part | What I used |
|---|---|
| Motherboard | MSI Z390-A Pro (Intel LGA1151, MS-7B98) |
| CPU | Intel Core i3-9100, 4 cores, up to 4.2 GHz, 65 W |
| RAM | 8 GB Crucial DDR4-2400 (CT8G4DFS824A) |
| Storage | Kingston 240 GB A400 SATA SSD |
| GPU 1 | Gigabyte GeForce RTX 3070 Gaming OC 8 GB (GV-N3070GAMING-OC-8GD) |
| GPU 2 | MSI GeForce RTX 3070 Gaming X Trio 8 GB |
| GPU 3 | EVGA GeForce RTX 3070 XC3 Ultra 8 GB, LHR (08G-P5-3755-KL) |
| GPU 4 | ASUS TUF Gaming GeForce RTX 3080 10 GB (TUF-RTX3080-10G-GAMING) |
| PSU | Thermaltake Toughpower Grand RGB 1200 W, 80+ Platinum, fully modular |
| Risers | Ubit PCIe risers and power splitter cables |
| Cooling | Antec case fans (5-pack) and Thermaltake Commander FP 10-port fan hub |
| Frame | Preassembled aluminum frame with space for 8 GPUs |

![MSI RTX 3070 graphics card with three fans](/assets/img/posts/mining-rig/03-msi-rtx-3070.png)
*The MSI RTX 3070 before installation. A card this wide needs space from its neighbors.*

The EVGA card is marked **LHR**, for Lite Hash Rate. NVIDIA limited Ethereum mining performance on these cards to leave more of them available for gamers.

## Lab steps

### Step 1: Build the base system

**Why we're doing this:** The core computer has to work before any of the GPUs can mine.

1. Mount the motherboard.
    - Secure it to the frame on standoffs so the board doesn't touch the aluminum.
    - Install the CPU and its cooler. Apply thermal paste if the cooler doesn't already have some.
2. Add memory and storage.
    - Insert the RAM in the slot recommended by the motherboard manual.
    - Connect the SSD to the motherboard with a SATA data cable.
3. Connect the main power cables, with the PSU switched off and unplugged.
    - Connect the 24-pin motherboard cable, the CPU power cable, and SATA power for the SSD.

**What you learned:** The motherboard, CPU, RAM, and SSD run the operating system that controls the rest of the rig.

### Step 2: Install the GPUs on risers

**Why we're doing this:** Risers spread the cards across the frame, giving each GPU room to cool itself.

1. Mount each card.
    - Place the GPU in its riser and secure both to the frame.
    - Connect each riser's data cable to a PCIe slot on the motherboard.
2. Power the cards and risers.
    - Connect PCIe power cables from the PSU to every GPU.
    - Connect power to each riser. Use PCIe power for the risers rather than SATA adapters, which can overheat.
    - Spread high-power cards across separate PSU cables where you can.
3. Install the cooling fans.
    - Attach the case fans to the frame so they all move air in the same direction.
    - Connect the fans to the fan hub, set the fan controls, and route loose cables out of the airflow path.
4. Check the electrical load before switching on.
    - Account for everything else on the same household circuit.
    - A surge protector helps with voltage spikes. It won't prevent an overloaded circuit from overheating.

![Diagram comparing direct GPU power cables, daisy-chained connectors, and splitters](/assets/img/posts/mining-rig/04-gpu-psu-cable-diagram.png)
*Direct, daisy-chained, and split PCIe power connections. Split connectors share one cable's capacity. The diagram's wattage labels are higher than standard PCIe connector ratings, so follow the cable and PSU manufacturer's limits.*

**What you learned:** Each GPU needs a data connection to the motherboard and enough power for both the card and its riser.

### Step 3: Install Windows and the GPU drivers

**Why we're doing this:** Mining software needs the GPU driver to communicate with the cards.

1. Install the OS.
    - Create a bootable USB drive for Windows or Linux. I used Windows.
    - Boot from the USB drive and install the OS onto the SSD.
2. Install NVIDIA's driver.
    - Download it from NVIDIA's website.
    - Restart and open Device Manager to confirm all four GPUs appear.
3. Secure the machine.
    - Use a strong account password and keep the firewall on.
    - Don't expose remote access directly to the internet.

**What you learned:** Confirming that Windows sees every GPU separates driver problems from mining configuration problems.

### Step 4: Set up NiceHash and Bitcoin payouts

**Why we're doing this:** The miner needs to get work from NiceHash and know which account should receive the Bitcoin.

1. Create a NiceHash account.
    - Enable two-factor authentication to protect the account holding your earnings.
    - Find your NiceHash mining address in the account's mining dashboard.
2. Install the mining software.
    - Download NiceHash Miner or NiceHash QuickMiner from NiceHash's official website. Fake miners are a common way to spread malware.
    - QuickMiner is a simple Windows option. It runs Excavator, NiceHash's own GPU miner, and handles the connection to NiceHash for you.
    - Enter your mining address and give the rig a generic name such as `rig1`.
3. Start mining.
    - Check which algorithm the miner is using. Before Ethereum's Merge, QuickMiner used DaggerHashimoto by default. NiceHash Miner can also switch to whichever supported algorithm is currently most profitable.
    - Check each GPU's hashrate in the miner and confirm the rig is online in NiceHash Rig Manager.
4. Check your Bitcoin payouts.
    - Track payments in your NiceHash account. NiceHash pays miners in BTC once they reach its minimum payment threshold.
    - To move the BTC out, withdraw it to a Bitcoin (BTC) receiving address from your own wallet or an exchange. Check the address and the withdrawal fee first. Never give mining software your wallet's private key or recovery phrase.

These are general setup steps. The menus and available algorithms can change between versions.

![Monitor showing GPU monitoring tools, mining output, and a VPN](/assets/img/posts/mining-rig/05-mining-monitor.png)
*The rig running on Windows, with GPU monitoring at the top and the miner's console below. I covered the console output for privacy.*

**What you learned:** NiceHash handles the connection to the buyer's pool, and you can get paid in BTC for running a different mining algorithm.

### Step 5: Tune the GPUs

**Why we're doing this:** Lowering power use can save more in electricity than a small drop in hashrate costs.

1. Install MSI Afterburner or a similar tool.
    - Note the default hashrate, power draw, and temperature before changing anything.
2. Apply settings to each card.
    - I recorded the settings in the table below.

3. Test for stability.
    - Change one setting at a time in small steps. Two cards of the same model won't always handle identical settings.
    - Watch for crashes, falling hashrates, and rejected or invalid shares. If you see any, undo the last change.

| Setting | RTX 3070 | RTX 3080 |
|---|---|---|
| Core clock | -500 MHz | 0 MHz |
| Memory clock | +1200 MHz | +1050 MHz |
| Power limit | 48% | 56% |
| Fan speed | 50% | 50–52% (custom curve) |
| Hashrate | 58–60 MH/s | 92–95 MH/s |
| Efficiency | 530 KH/W | 430–445 KH/W |
| Temperature | 39–42°C | 44–47°C |

The memory offsets are positive because Ethash spends a lot of time reading GPU memory. The power limits cap how much electricity each card can use.

**What you learned:** A good tuning profile gets the most accepted work per watt while keeping the card stable.

### Step 6: Keep the rig running

**Why we're doing this:** The rig may run unattended for hours, and it doesn't earn anything while it's stopped.

1. Increase virtual memory.
    - In Windows, search for **View advanced system settings**, open **Performance** settings, then go to **Advanced > Virtual memory**.
    - Increase the paging file on the SSD. Windows uses this file when RAM fills up.
2. Set up automatic recovery.
    - Set the miner to start on boot and load the saved GPU tuning profile.
    - QuickMiner also has a watchdog that restarts the mining process if something fails.
3. Monitor the main numbers.
    - Track hashrate, power, temperature, and accepted versus rejected shares using the miner, NiceHash Rig Manager, or MSI Afterburner.

**What you learned:** Autostart and automatic restarts recover the rig from common interruptions, while monitoring catches quieter drops in performance.

### Step 7: Maintain the rig

**Why we're doing this:** Dust traps heat in fans and heatsinks, so a dirty card runs hotter.

1. Clean it once a month.
    - Shut down and unplug the rig.
    - Use compressed air and a lint-free cloth, and hold the fan blades still while blowing air through them.
2. Inspect the connections.
    - Look for loose risers and power plugs, and for any discoloration or melted plastic.
3. Update carefully.
    - Check for driver and miner updates, and install them one at a time.
    - Record the current versions first so you can roll back if performance drops.

**What you learned:** Regular maintenance and a baseline of normal readings make it easier to spot a problem early.

## Under the hood

This is what happens after the miner starts:

1. **The miner connects to NiceHash.** It sends the mining address and worker name. NiceHash forwards work from the pool chosen by the buyer who rented the hashpower. The job contains candidate block data and a target for shares.
2. **The GPUs prepare their memory.** For Ethash, each GPU builds a large dataset called a **DAG** in its video memory. The DAG grows over time, and a card can't mine that coin once the DAG no longer fits. Ethereum's DAG passed 5 GB in 2022, which still fit in my 8 GB and 10 GB cards.
3. **The GPUs test nonces in parallel.** The CPU runs the miner and handles network traffic. Each GPU runs many threads, with each thread testing different nonces for the same job.
4. **The miner returns shares.** When a result meets the pool's easier target, the miner sends it back through NiceHash, which credits the miner in BTC. If the share arrives after the pool moved to a new job, it's **stale** and usually doesn't count.
5. **An occasional share becomes a block.** If a share also meets the network's harder target, the pool broadcasts that block. Other nodes verify it, and the pool credits the buyer for the rented hashpower.
6. **The GPU adjusts itself as it runs.** The card changes its clock speeds to stay within its power and temperature limits. When the pool sends a new job, the GPUs abandon the old one and start again.

## Follow-up

I may write a future follow-up on reusing these GPUs for password auditing in a lab. Checking password guesses is another task where thousands of independent calculations can run in parallel.

## Key takeaways / skills demonstrated

- **Hardware assembly:** Built a four-GPU system with PCIe risers, a modular PSU, and open-frame cooling.
- **Power and thermal management:** Connected multiple GPUs and risers and tuned each card model for efficiency.
- **System administration:** Installed Windows and GPU drivers, and set up automatic recovery.
- **Monitoring and maintenance:** Tracked hashrate, temperature, and power, with monthly cleaning.
- **Cost analysis:** Converted power draw into kWh and compared electricity cost with mining revenue.
- **Security awareness:** Protected wallet credentials and learned how unauthorized mining can appear on a host.

## Troubleshooting

| Problem | What to check |
|---|---|
| GPU not detected | Power off and reseat the riser and its data cable. Check riser power, try another PCIe slot, and look for driver errors in Device Manager. |
| Rig shuts down or restarts under load | Check total power draw and PSU cables. Replace loose or damaged cables and avoid overloading splitters. |
| High temperatures | Clean out dust, check fan direction, lower the power limit, or reduce the overclock. Check memory temperature as well as core temperature. |
| Hashrate drops | Look for thermal or power throttling. Restore default settings and retune gradually. |
| Many rejected or stale shares | For invalid shares, lower the memory overclock. For stale shares, check the network connection and restart the NiceHash miner if needed. |
| Miner crashes at startup | Check RAM and virtual memory. Confirm the algorithm's data fits in each GPU's memory. |
| Miner runs but there's no payout | Verify the NiceHash mining address and check that the rig appears in Rig Manager. Check the unpaid balance against NiceHash's minimum payment threshold, and look at accepted shares. |

## Sources

- [Original Medium post](https://medium.com/@abelkiros/home-lab-running-crypto-mining-rig-8baee9abc54e)
- [Bitcoin Developer Guide: Mining](https://developer.bitcoin.org/devguide/mining.html)
- [ethereum.org: The Merge](https://ethereum.org/roadmap/merge/)
- [NiceHash: Ethereum is not minable anymore. What now?](https://www.nicehash.com/blog/post/ethereum-is-not-minable-anymore-what-now)
- [NVIDIA GeForce RTX 30 Series specifications](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/)
- [PCWorld: RTX 30 Series spec comparison](https://www.pcworld.com/article/393413/nvidia-geforce-rtx-30-series-vs-geforce-rtx-20-series-full-spec-comparison.html)
- [NiceHash: What is NiceHash and how does it work?](https://www.nicehash.com/support/general-help/nicehash-service/what-is-nicehash-and-how-it-works/)
- [NiceHash: How to start mining with QuickMiner](https://www.nicehash.com/blog/post/how-to-start-mining-with-nicehash-quickminer-official-guide)
- [NiceHash: How to get a mining address](https://www.nicehash.com/support/mining-help/general-help/how-to-get-nicehash-mining-address)
- [NiceHash: When and how do you get paid?](https://www.nicehash.com/support/mining-help/earnings-and-payments/when-and-how-do-you-get-paid)
- [NiceHash: How to withdraw Bitcoin](https://www.nicehash.com/support/general-help/wallet/how-to-withdraw-bitcoin-btc)
- [WhatToMine: RTX 3070 Ethereum hashrate](https://whattomine.com/coins/151-eth-ethash/gpus/64-nvidia-geforce-rtx-3070-lhr)
- [WhatToMine: GPU profitability](https://whattomine.com/gpus)
- [Kaspa Wiki: Mining](https://wiki.kaspa.org/en/mining)
- [NiceHash: Powering USB risers with SATA](https://www.nicehash.com/blog/post/why-should-you-not-power-usb-risers-with-sata-power-connectors)
