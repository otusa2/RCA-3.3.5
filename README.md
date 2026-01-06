<h1>RaidCooldownAnnouncer (RCA)</h1>

<p><strong>Wrath of the Lich King 3.3.5a</strong></p>

<p>
Tired of asking <em>"Who used Innervate?"</em> or missing that clutch BoP?
RaidCooldownAnnouncer is a lightweight addon that announces important raid
and party cooldowns when they are used — straight to chat.
</p>

<hr />

<h2>⚠️ IMPORTANT INSTALLATION NOTE</h2>

<p>
When downloading from GitHub (for example using <strong>"Download ZIP"</strong>),
the extracted folder may have <code>-main</code> or a similar suffix.
</p>

<p>
<strong>You MUST rename the folder to exactly:</strong>
</p>

<pre><code>RaidCooldownAnnouncer</code></pre>

<p>The final folder structure must look like this:</p>

<pre><code>
World_of_Warcraft_Folder
└── Interface
    └── AddOns
        └── RaidCooldownAnnouncer
            ├── RaidCooldownAnnouncer.toc
            ├── RaidCooldownAnnouncer.lua
            └── ...
</code></pre>

<p>
If the folder name is incorrect, the addon will <strong>not load</strong>.
</p>

<hr />

<h2>✨ Features</h2>

<ul>
  <li><strong>Cooldown Announcements</strong><br />
      Announces selected cooldowns when used by group members.</li>

  <li><strong>Smart Chat Channel</strong><br />
      Automatically announces to:
      <ul>
        <li><code>PARTY</code> chat while in a party</li>
        <li><code>RAID</code> chat while in a raid</li>
      </ul>
      Seamlessly handles party-to-raid conversion.
  </li>

  <li><strong>Highly Configurable</strong>
    <ul>
      <li>Add or remove tracked spells</li>
      <li>Enable / disable announcements</li>
      <li>Announce only your own casts</li>
      <li>Announce only casts targeted on you</li>
      <li>Ask-on-join prompt (or auto-enable)</li>
    </ul>
  </li>

  <li><strong>Simple Interface</strong><br />
      Access options via slash commands or the Interface Options panel.</li>

  <li><strong>Duplicate Prevention</strong><br />
      Prevents spam from repeated spell/target combinations.</li>
</ul>

<hr />

<h2>📜 Default Tracked Spells</h2>

<p><em>(Fully configurable — these are just defaults)</em></p>

<ul>
  <li>Innervate</li>
  <li>Rebirth</li>
  <li>Blessing of Freedom</li>
  <li>Blessing of Protection</li>
  <li>Fear Ward</li>
  <li>Soulstone Resurrection</li>
</ul>

<hr />

<h2>⌨️ Slash Commands</h2>

<pre><code>
/rca           - Show available commands and current status
/rca on        - Enable announcements
/rca off       - Disable announcements
/rca config    - Open the options panel
/rca test      - Send a test message (requires active group)
/rca status    - Show current addon and session status
/rca debug     - Toggle debug output (session only)
</code></pre>

<hr />

<h2>📦 Installation</h2>

<ol>
  <li>Download the latest release (.zip)</li>
  <li>Extract the folder</li>
  <li>Rename it to <code>RaidCooldownAnnouncer</code> if needed</li>
  <li>Place it into:
    <pre><code>World of Warcraft\Interface\AddOns\</code></pre>
  </li>
  <li>Enable the addon at the character select screen</li>
</ol>

<hr />

<h2>📋 Requirements</h2>

<ul>
  <li><strong>World of Warcraft</strong> — Wrath of the Lich King (3.3.5a)</li>
  <li><strong>Ace3 Library</strong>
    <ul>
      <li>Listed as <code>OptionalDeps</code></li>
      <li>Often included with many addons</li>
      <li>Must be installed separately if missing</li>
    </ul>
  </li>
</ul>

<hr />

<h2>🧩 Compatibility Notes</h2>

<ul>
  <li><strong>Client:</strong> WoW 3.3.5a</li>
  <li><strong>Server:</strong> Designed for 3.3.5a servers</li>
  <li>Tested on <strong>Warmane Onyxia (TBC content)</strong></li>
</ul>

<p>
⚠️ Spell names and IDs may differ between servers or expansion phases.
For example:
</p>

<ul>
  <li><code>Blessing of Protection</code> vs <code>Hand of Protection</code></li>
</ul>

<p>
Adjust the tracked spell list as needed.
Combat log behavior may also vary slightly depending on server core.
</p>

<hr />

<p><strong>No bloat. No spam. Just the cooldown info your raid actually needs.</strong></p>
