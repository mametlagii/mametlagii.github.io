---
layout: post
title: "Konfigurasi singbox terbaru"
description: "Contoh penerapan konfigurasi singbox di versi terbaru."
category: "Network"
reading_time: "4 menit"
art: "art-notes"
---
<!--Judul yang disarankan: Konfigurasi Sing-box Terbaru: Panduan Setup TUN Mode, DNS DoH, dan Load Balancing-->

<div style="font-family: inherit; line-height: 1.75;">
  <p>
    Dalam dunia manajemen jaringan modern dan <i><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+proxy+routing&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">proxy routing</a></i>, <b><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+sing-box&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">sing-box</a></b> semakin populer karena performa yang ringan, fleksibel, serta dukungan protokol yang sangat lengkap. Seiring pembaruan versi terbarunya, struktur konfigurasi JSON sing-box juga mengalami penyempurnaan—terutama pada bagian pemisahan DNS, aturan <i>routing</i> berbasis <code>action</code>, hingga stabilitas antarmuka <b><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+TUN+Mode+networking&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">TUN Mode</a></b>.
  </p><p></p><div class="separator" style="clear: both; text-align: center;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgGQPnxBD7pKg28O7UlQ87FGNCJxf7u3d5HIP-q1bxVcFdm1zAdALaO7VSuFkqs78KnEZyEJH7XEIgH4M03SI_3NpCOJMuTe4LLphNSb4GuIicJXWZnHdIBibQK_gAwPKmxTGjMQUoyFdC5y9_XZ2gc5Tt1Bl39noIFXgPDS0kPtCJwBxWLxv-BaD__OB0/s1600/image.png" style="margin-left: 1em; margin-right: 1em;"><img data-original-height="548" data-original-width="1264" height="278" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgGQPnxBD7pKg28O7UlQ87FGNCJxf7u3d5HIP-q1bxVcFdm1zAdALaO7VSuFkqs78KnEZyEJH7XEIgH4M03SI_3NpCOJMuTe4LLphNSb4GuIicJXWZnHdIBibQK_gAwPKmxTGjMQUoyFdC5y9_XZ2gc5Tt1Bl39noIFXgPDS0kPtCJwBxWLxv-BaD__OB0/w640-h278/image.png" width="640" /></a></div><br /><span style="font-family: inherit;">Pada artikel kali ini, kita akan membedah contoh konfigurasi </span><b style="font-family: inherit;">sing-box</b><span style="font-family: inherit;"> terbaru yang sudah dilengkapi fitur </span><b style="font-family: inherit;">DNS-over-HTTPS (DoH)</b><span style="font-family: inherit;">, </span><b style="font-family: inherit;">Load Balancing (URLTest)</b><span style="font-family: inherit;">, pemblokiran otomatis QUIC (UDP 443) agar koneksi lebih stabil, serta dukungan </span><b style="font-family: inherit;"><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=Clash+API+documentation&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">Clash API</a></b><span style="font-family: inherit;"> untuk pemantauan melalui dashboard.</span><p></p>

  <blockquote style="background: rgba(59, 130, 246, 0.08); border-left: 4px solid rgb(59, 130, 246); border-radius: 0px 8px 8px 0px; margin: 18px 0px; padding: 10px 16px;">
    <b>Catatan Keamanan:</b> Untuk menjaga keamanan dan mematuhi panduan komunitas, seluruh alamat IP server, port, dan kata sandi (<i>password</i>) pada konfigurasi di bawah ini telah disamarkan (<i>masked</i>). Silakan ganti bagian <i>placeholder</i> dengan kredensial server pribadi milik Anda sendiri.
  </blockquote>

  <h3>Fitur Utama pada Konfigurasi Ini</h3>
  <ul>
    <li><b>DNS Modern (DoH &amp; Direct):</b> Memisahkan kueri DNS jarak jauh menggunakan <i>DNS-over-HTTPS</i> (<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=1.1.1.1+DNS+server&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">1.1.1.1</a>) melalui jalur TUN dan DNS langsung (<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=1.0.0.1+DNS+server&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">1.0.0.1</a>) saat berada di mode <i>direct</i>.</li>
    <li><b>Dual Inbound (TUN &amp; Mixed):</b> Mendukung penangkapan trafik tingkat sistem melalui antarmuka <code>tun-in</code> sekaligus menyediakan port <i>proxy</i> lokal <code>7890</code> (HTTP/SOCKS5).</li>
    <li><b>Auto-Failover / Load Balancing (URLTest):</b> Secara otomatis memilih server dengan latensi terbaik setiap 1 menit menggunakan toleransi 150ms.</li>
    <li><b>Routing Action Terbaru:</b> Menggunakan sintaks modern seperti <code>sniff</code>, <code>hijack-dns</code>, serta penolakan trafik UDP port 443 untuk mencegah kendala protokol QUIC.</li>
    <li><b>Clash API &amp; Cache File:</b> Memudahkan pemantauan koneksi secara <i>real-time</i> melalui dashboard eksternal pada port <code>9090</code>.</li>
  </ul>

  <h3>Contoh Konfigurasi Sing-box Terbaru (Masked)</h3>
  <p>Salin kode JSON di bawah ini dan sesuaikan nilai pada bagian <code>server</code>, <code>server_port</code>, serta <code>password</code> dengan milik Anda:</p>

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
      "type": "<a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=define+shadowsocks+protocol&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">shadowsocks</a>",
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
    "rules": [
      {
        "action": "sniff"
      },
      {
        "protocol": "dns",
        "action": "hijack-dns"
      },
      {
        "network": "udp",
        "port": 443,
        "action": "reject"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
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

  <h3>Penjelasan Singkat Bagian Penting</h3>
  <ol>
    <li><b>Blok <code>dns</code>:</b> Strategi disetel ke <code>prefer_ipv4</code> untuk meminimalkan masalah resolusi pada jaringan yang belum sepenuhnya mendukung IPv6.</li>
    <li><b>Blok <code>inbounds</code>:</b> Nilai <code>mtu: 1400</code> pada <code>tun-in</code> cukup aman untuk mencegah fragmentasi paket pada berbagai jenis koneksi ISP.</li>
    <li><b>Blok <code>route</code>:</b> Penambahan <code>"default_domain_resolver": "dns-direct"</code> memastikan sing-box tidak mengalami kebuntuan (<i>loop</i>) saat melakukan resolusi awal domain server.</li>
    <li><b>Blok <code>experimental</code>:</b> Jika dashboard Clash API dapat diakses dari jaringan lokal (<code>0.0.0.0:9090</code>), sangat disarankan untuk mengisi parameter <code>secret</code> demi keamanan tambahan.</li>
  </ol>

  <h3>Cara Penggunaan</h3>
  <p>
    Simpan konfigurasi di atas dengan nama file misalnya <code>config.json</code>, lalu jalankan pengecekan sintaks menggunakan perintah berikut sebelum mengaktifkannya:
  </p>
  <pre style="background: rgb(30, 41, 59); border-radius: 8px; border: 1px solid rgb(51, 65, 85); color: #f8fafc; font-size: 13px; overflow-x: auto; padding: 12px 16px;"><code><a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=sing-box+check+command+usage&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">sing-box check</a> -c config.json</code></pre>
  <p>
    Jika tidak ada pesan galat (<i>error</i>) yang muncul, konfigurasi sudah siap dijalankan pada perangkat Linux, Windows, macOS, maupun <a data-preview="" href="https://www.google.com/search?ved=1t:260882&amp;q=install+sing-box+on+OpenWRT&amp;bbid=3175217394038098022&amp;bpid=3654663095839977930" target="_blank">router OpenWRT</a> Anda.
  </p>

  <hr style="border-color: rgba(148, 163, 184, 0.3) currentcolor currentcolor; border-image: none; border-style: solid none none; border-top: 1px solid rgba(148, 163, 184, 0.3); border-width: 1px 0px 0px; border: 0px; margin: 24px 0px;" />
  <p style="font-size: 0.9em; opacity: 0.8;">
    <i>Disclaimer: Artikel ini dibuat semata-mata untuk tujuan edukasi, manajemen jaringan, dan pembelajaran konfigurasi routing. Gunakan selalu layanan dan server yang sah sesuai dengan kebijakan jaringan masing-masing.</i>
  </p>
</div>
