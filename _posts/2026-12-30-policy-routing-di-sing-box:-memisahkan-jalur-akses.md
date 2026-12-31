---
layout: post
title: "Policy Routing di sing-box: Memisahkan Jalur Akses"
description: "Policy Routing di sing-box: Memisahkan Jalur Akses."
category: "Network"
reading_time: "4 menit"
art: "art-notes"
---
<!--Judul yang disarankan: Policy Routing Sing-box: Cara Memisahkan Trafik Banking, Sosmed, Streaming, Game, dan Download-->

<div style="font-family: inherit; line-height: 1.75;">
  <p>
    Setelah konfigurasi dasar <b><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=what+is+sing-box&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">sing-box</a></b> berjalan stabil dengan <a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+TUN+Mode+networking&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">TUN Mode</a> dan <a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+DNS-over-HTTPS&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">DNS-over-HTTPS</a>, tahap berikutnya yang paling terasa manfaatnya adalah <b><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+policy+routing&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">policy routing</a></b> (aturan pemisahan trafik). Dengan memetakan lalu lintas ke jalur yang tepat, aplikasi sensitif tidak perlu ikut terhambat oleh antrean unduhan besar atau fluktuasi server.
  </p>

  <p>
    Pada draf ini, kita menyusun contoh pembagian jalur untuk lima kategori umum: <b>banking</b> (lebih aman diarahkan <code>direct</code> agar minim risiko blokir OTP/fraud), <b>sosmed</b>, <b>video streaming</b>, <b>game</b> (latensi rendah/stabil), serta <b>download</b> (bisa dipisah ke node khusus atau jalur langsung).
  </p>

  <blockquote style="background: rgba(59, 130, 246, 0.08); border-left: 4px solid rgb(59, 130, 246); border-radius: 0px 8px 8px 0px; margin: 18px 0px; padding: 10px 16px;">
    <b>Catatan Keamanan &amp; Kepatuhan:</b> Seluruh alamat IP, port, kata sandi, dan <i><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=network+rule-set+definition&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">rule-set</a></i> eksternal pada contoh di bawah menggunakan <i>placeholder</i> yang disamarkan (<i>masked</i>). Sesuaikan URL <code>rule_set</code> dengan repositori SRS/JSON resmi atau daftar domain yang Anda kelola sendiri.
  </blockquote>

  <h3>Pemetaan Jalur per Kategori</h3>
  <ul>
    <li><b>Banking:</b> Diarahkan ke <code>direct</code> untuk menjaga konsistensi IP lokal dan mengurangi potensi verifikasi berlapis.</li>
    <li><b>Sosmed:</b> Diarahkan ke <code>SOSMED-OUT</code> (selector/outbound khusus media sosial) agar perpindahan media tetap responsif.</li>
    <li><b>Video Streaming:</b> Diarahkan ke <code>STREAM-OUT</code> agar <i>bitrate</i> adaptif tidak mudah turun saat <i>failover</i>.</li>
    <li><b>Game:</b> Diarahkan ke <code>GAME-OUT</code> dengan fokus menjaga kestabilan rute (hindari perpindahan node mendadak di tengah sesi).</li>
    <li><b>Download:</b> Diarahkan ke <code>DOWNLOAD-OUT</code> (bisa <code>direct</code> untuk CDN lokal atau node berkuota/bandwidth besar).</li>
  </ul>

  <h3>Contoh Konfigurasi Sing-box Berbasis Aturan (Masked)</h3>
  <p>
    Contoh di bawah melanjutkan struktur <code>dns</code>, <code>inbounds</code>, dan <code>experimental</code> dari draf sebelumnya, lalu menambahkan <i>outbound</i> per kategori serta <code>rule_set</code> pada blok <code>route</code>:
  </p>

  <pre style="background: rgb(30, 41, 59); border-radius: 8px; border: 1px solid rgb(51, 65, 85); color: #f8fafc; font-size: 13px; line-height: 1.5; overflow-x: auto; padding: 16px;"><code>{
  "log": {
    "level": "info",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "tag": "dns-remote",
        "type": "https",
        "server": "1.1.1.1",
        "detour": "TUN"
      },
      {
        "tag": "dns-direct",
        "type": "udp",
        "server": "1.0.0.1"
      }
    ],
    "rules": [
      {
        "clash_mode": "direct",
        "server": "dns-direct"
      },
      {
        "rule_set": [
          "<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=geosite-banking+domains&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">geosite-banking</a>"
        ],
        "server": "dns-direct"
      }
    ],
    "final": "dns-remote",
    "strategy": "prefer_ipv4"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30"
      ],
      "mtu": 1400,
      "auto_route": true,
      "strict_route": true
    },
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "127.0.0.1",
      "listen_port": 7890
    }
  ],
  "outbounds": [
    {
      "type": "selector",
      "tag": "TUN",
      "outbounds": [
        "Load Balancing",
        "Node-ID-Jakarta",
        "Node-SG-Singapore",
        "direct"
      ],
      "default": "Load Balancing",
      "interrupt_exist_connections": false
    },
    {
      "type": "selector",
      "tag": "SOSMED-OUT",
      "outbounds": [
        "Node-SG-Singapore",
        "Node-ID-Jakarta",
        "TUN",
        "direct"
      ],
      "default": "Node-SG-Singapore",
      "interrupt_exist_connections": false
    },
    {
      "type": "selector",
      "tag": "STREAM-OUT",
      "outbounds": [
        "Node-SG-Singapore",
        "TUN",
        "direct"
      ],
      "default": "Node-SG-Singapore",
      "interrupt_exist_connections": false
    },
    {
      "type": "selector",
      "tag": "GAME-OUT",
      "outbounds": [
        "Node-ID-Jakarta",
        "Node-SG-Singapore",
        "direct"
      ],
      "default": "Node-ID-Jakarta",
      "interrupt_exist_connections": true
    },
    {
      "type": "selector",
      "tag": "DOWNLOAD-OUT",
      "outbounds": [
        "direct",
        "Node-SG-Singapore",
        "TUN"
      ],
      "default": "direct",
      "interrupt_exist_connections": false
    },
    {
      "type": "urltest",
      "tag": "Load Balancing",
      "outbounds": [
        "Node-ID-Jakarta",
        "Node-SG-Singapore"
      ],
      "url": "https://www.gstatic.com/generate_204",
      "interval": "1m",
      "tolerance": 150,
      "idle_timeout": "10m",
      "interrupt_exist_connections": false
    },
    {
      "type": "shadowsocks",
      "tag": "Node-ID-Jakarta",
      "server": "YOUR_SERVER_ID_IP_OR_DOMAIN",
      "server_port": 10000,
      "method": "aes-256-gcm",
      "password": "YOUR_SHADOWSOCKS_PASSWORD_HERE"
    },
    {
      "type": "shadowsocks",
      "tag": "Node-SG-Singapore",
      "server": "YOUR_SERVER_SG_IP_OR_DOMAIN",
      "server_port": 10000,
      "method": "aes-256-gcm",
      "password": "YOUR_SHADOWSOCKS_PASSWORD_HERE"
    },
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rule_set": [
      {
        "tag": "geosite-banking",
        "type": "remote",
        "format": "binary",
        "url": "https://example.invalid/rules/geosite-banking.srs",
        "download_detour": "direct"
      },
      {
        "tag": "geosite-sosmed",
        "type": "remote",
        "format": "binary",
        "url": "https://example.invalid/rules/geosite-sosmed.srs",
        "download_detour": "TUN"
      },
      {
        "tag": "geosite-streaming",
        "type": "remote",
        "format": "binary",
        "url": "https://example.invalid/rules/geosite-streaming.srs",
        "download_detour": "TUN"
      },
      {
        "tag": "<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=geosite-games+domains&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">geosite-games</a>",
        "type": "remote",
        "format": "binary",
        "url": "https://example.invalid/rules/geosite-games.srs",
        "download_detour": "direct"
      },
      {
        "tag": "geosite-download",
        "type": "remote",
        "format": "binary",
        "url": "https://example.invalid/rules/geosite-download.srs",
        "download_detour": "direct"
      }
    ],
    "rules": [
      {
        "action": "sniff"
      },
      {
        "protocol": "dns",
        "action": "hijack-dns"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
      },
      {
        "rule_set": [
          "geosite-banking"
        ],
        "outbound": "direct"
      },
      {
        "rule_set": [
          "geosite-games"
        ],
        "outbound": "GAME-OUT"
      },
      {
        "rule_set": [
          "geosite-streaming"
        ],
        "outbound": "STREAM-OUT"
      },
      {
        "rule_set": [
          "geosite-sosmed"
        ],
        "outbound": "SOSMED-OUT"
      },
      {
        "rule_set": [
          "geosite-download"
        ],
        "outbound": "DOWNLOAD-OUT"
      },
      {
        "network": "udp",
        "port": 443,
        "outbound": "STREAM-OUT"
      },
      {
        "clash_mode": "direct",
        "outbound": "direct"
      },
      {
        "clash_mode": "global",
        "outbound": "TUN"
      }
    ],
    "final": "TUN",
    "auto_detect_interface": true,
    "default_domain_resolver": "dns-direct"
  },
  "experimental": {
    "cache_file": {
      "enabled": true,
      "store_dns": true
    },
    "clash_api": {
      "external_controller": "0.0.0.0:9090",
      "external_ui": "ui",
      "secret": "YOUR_API_SECRET_OPTIONAL",
      "default_mode": "Rule"
    }
  }
}</code></pre>

  <h3>Checklist Sebelum Dipakai di Produksi</h3>
  <ol>
    <li><b>Urutan rule itu krusial:</b> Letakkan <code>sniff</code> di paling atas agar deteksi domain/SNI akurat, lalu <code>ip_is_private</code> dan <code>geosite-banking</code> sebelum aturan kategori yang lebih luas.</li>
    <li><b>Hati-hati dengan UDP 443 (<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+QUIC+protocol&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">QUIC</a>):</b> Pada draf dasar sebelumnya, UDP 443 di-<code>reject</code>. Jika Anda mengarahkan streaming ke <code>STREAM-OUT</code>, pastikan pengujian dilakukan apakah QUIC perlu diizinkan atau tetap ditolak sesuai kondisi ISP.</li>
    <li><b>Pisahkan <code>interrupt_exist_connections</code>:</b> Untuk <code>GAME-OUT</code>, nilai <code>true</code> membantu memutus sesi lama saat Anda mengganti node secara manual; untuk unduhan besar, biarkan <code>false</code>.</li>
    <li><b>Validasi sintaks:</b> Jalankan <code><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=sing-box+check+config.json+usage&amp;bbid=3175217394038098022&amp;bpid=346521475505447186" target="_blank">sing-box check -c config.json</a></code> setelah mengganti URL <code>rule_set</code>.</li>
  </ol>

  <hr style="border-color: rgba(148, 163, 184, 0.3) currentcolor currentcolor; border-image: none; border-style: solid none none; border-top: 1px solid rgba(148, 163, 184, 0.3); border-width: 1px 0px 0px; border: 0px; margin: 24px 0px;" />
  <p style="font-size: 0.9em; opacity: 0.8;">
    <i>Catatan: Sesuaikan daftar domain/SRS dengan kebutuhan jaringan Anda dan patuhi kebijakan keamanan maupun regulasi setempat.</i>
  </p>
</div>
