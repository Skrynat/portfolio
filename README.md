# Natanel Skribovski — IT Portfolio

**IT Infrastructure · Systems Administration · Technical Support · Automation**

Calgary, Alberta, Canada

CompTIA A+ and Google IT Support certified IT professional with hands-on experience administering Linux and Windows environments, managing virtualized infrastructure, troubleshooting hardware and software, and developing workflow automation solutions.

This portfolio showcases practical projects, technical investigations, and the decisions behind their implementation.

## Featured Projects

### Personal Homelab — Linux, Networking & Virtualization

Designed and maintain a self-hosted infrastructure environment on a Lenovo ThinkCentre Tiny running Proxmox VE, with a separate Linux workstation for local compute.

- Deploy and administer Debian VMs and LXC containers; isolate services by responsibility and troubleshoot Linux workloads.
- Configure Tailscale subnet routing and a separate application-access tailnet; document access-policy boundaries and remaining verification.
- Deploy AdGuard Home for internal DNS, Nginx as a private reverse proxy, and CouchDB for Obsidian LiveSync using Docker networking.
- Validate DNS resolution, reverse-proxy configuration, upstream authentication, and client connectivity; document service dependencies and recovery work.
- Maintain modded Minecraft and Motion surveillance deployments, with Minecraft normally stopped when not needed.

**Technologies:** Proxmox VE, Debian, LXC, Docker, Nginx, AdGuard Home, Tailscale, CouchDB, SSH, Motion

[Explore the homelab repository](https://github.com/Skrynat/homelab)

### Local LLM Inference Benchmarking

Built a repeatable performance evaluation workflow for running local models on a resource-constrained workstation (Intel i5-14600KF, 32 GB DDR5, Radeon RX 7600 with 8 GB VRAM).

- Completed 473 benchmark runs across seven GGUF models (472 successful), varying GPU and expert offloading, CPU affinity, threads, batch settings, cache precision and context depth.
- Recorded throughput, memory utilization, temperatures and failure states with a Python benchmark runner and machine-readable results.
- Measured a peak of 50.83 generation tokens/s; the selected Gemma QAT configuration reached 41.80 tokens/s with a 16,384-token synthetic prefilled context.
- Compared stability at increasing context depths, investigated runtime bottlenecks, and tested technical accuracy and conversational behavior separately.
- Published a reproducible benchmark dataset, runner, finalist configurations and analysis; distinguished performance measurements from model-quality conclusions.

**Technologies:** Arch Linux, llama.cpp, Vulkan, GGUF, Python, CSV/JSON, GPU/CPU resource monitoring

[Explore the benchmark report and data](https://github.com/Skrynat/homelab/blob/6858cf0960b99fe6dc3b799cf40950a07dfb5b4d/workstation/local-ai/benchmarks/2026-12-26/README.md)

### ThinkPad Linux Troubleshooting

A practical Linux troubleshooting project using an Arch Linux ThinkPad X1 Carbon, documenting investigations into hardware behaviour, kernel modules, and system performance.

- Investigate CPU power limits and performance behaviour.
- Diagnose Linux kernel module and watchdog issues.
- Apply hypothesis-driven troubleshooting and document observations, tests, and findings.

**Technologies:** Arch Linux, Linux kernel, systemd, hardware diagnostics

[Explore the ThinkPad repository](https://github.com/Skrynat/thinkpad-setup)

### Skrynat — Web Infrastructure & Service Automation

Built and deployed a public-facing service website for Skrynat Computer and IT Services, combining web infrastructure, security controls, and automated customer communications.

- Manage DNS, HTTPS, and production deployments through Cloudflare Pages and Wrangler.
- Separate production and protected preview environments using Cloudflare Access.
- Implement server-side form validation, Turnstile verification, and rate limiting.
- Automate internal service notifications and customer confirmations through Resend, with unique request references, duplicate-send protection, and partial-failure handling.
- Validate the application through automated tests and production checks.

**Technologies:** Astro, Cloudflare Pages, Wrangler, Cloudflare Access, Turnstile, WAF, Resend, Git

[Visit the live website](https://skrynat.com)

## Technical Skills

| Discipline | Technologies and capabilities |
| --- | --- |
| Operating systems | Windows 10/11, Arch Linux, Debian, systemd |
| Infrastructure | Proxmox VE, virtual machines, LXC containers, Docker, service and storage administration |
| Networking | TCP/IP, SSH, Tailscale, subnet routing, DNS, AdGuard Home, Nginx reverse proxy, remote administration |
| Technical support | PC hardware, peripherals, hardware and software diagnostics, structured troubleshooting |
| Automation | Power Automate, SharePoint, workflow logic, email automation |
| Web infrastructure | Cloudflare Pages, HTTPS, access controls, form security, deployment workflows |
| Local AI and performance evaluation | llama.cpp, Vulkan, GGUF, model offloading, benchmark automation, performance analysis |
| Development practices | Git, GitHub, automated testing, technical documentation |

## Certifications

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.credly.com/badges/c386780a-9a09-4b82-b707-3192443485c5/public_url"><img src="assets/comptia-a-ce-certification.1.png" alt="CompTIA A+ certification badge" width="140"></a>
    </td>
    <td align="center" width="50%">
      <a href="https://www.credly.com/badges/580f4250-2b16-46c8-868f-f54f85caa67b/public_url"><img src="assets/google-it-support-professional-certificate-v-3.png" alt="Google IT Support Professional Certificate badge" width="140"></a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>CompTIA A+</strong><br>Issued August 21, 2026<br>Expires August 21, 2029<br><a href="https://www.credly.com/badges/c386780a-9a09-4b82-b707-3192443485c5/public_url">Verify credential</a></td>
    <td align="center"><strong>Google IT Support Professional Certificate</strong><br>Issued November 2026<br><a href="https://www.credly.com/badges/580f4250-2b16-46c8-868f-f54f85caa67b/public_url">Verify credential</a></td>
  </tr>
</table>

## Contact

- **Email:** [work@skrynat.dev](mailto:work@skrynat.dev)
- **GitHub:** [Skrynat](https://github.com/Skrynat)
