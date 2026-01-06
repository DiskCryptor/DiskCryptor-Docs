<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="DiskCryptor_logo.png" title="DiskCryptor_logo.png" alt="" /><figcaption>DiskCryptor_logo.png</figcaption>
</figure></td>
<td><table>
<tbody>
<tr class="odd">
<td><div style="font-size:180%; margin: 0; padding: 0.1em;">
<p><strong>DiskCryptor</strong></p>
</div>
<p>Open source partition encryption solution</p></td>
</tr>
</tbody>
</table></td>
<td><ul>
<li><a href="Compilation" title="wikilink">DiskCryptor Compilation</a></li>
<li><a href="Console" title="wikilink">Console version commands</a></li>
<li><a href="Bootloader" title="wikilink">Bootloader options</a></li>
</ul></td>
<td><ul>
<li><a href="LiveCD" title="wikilink">Windows LiveCD integration</a></li>
<li><a href="RNG" title="wikilink">Random Number Generator</a></li>
<li><a href="Volume" title="wikilink">Encrypted partition format</a></li>
</ul></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<thead>
<tr class="header">
<th><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Description</p>
</h2></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>DiskCryptor is an open encryption solution that offers encryption of all disk partitions, including the system partition. The fact of openess goes in sharp contrast with the current situation, where most of the software with comparable functionality is completely proprietary, which makes it unacceptable to use for protection of confidential data.</p>
<p>Originally DiskCryptor was developed as a replacement for DriveCrypt Plus Pack and PGP . However the current aim of the project is to create the best product in its category. Moreover, in the future, considerable effort will be devoted to the creation of detailed documentation, explaining the internal mechanics of the program, which would be the best confirmation and demonstration of its security.</p>
<p>DiskCryptor releases from 0.1 to 0.4 were fully compatible with TrueCrypt, as they used a corresponding partition format and encrypted data with AES-256 algorithm in LRW mode. Starting from DiskCryptor 0.5, the program relies upon its own partition format, developed specifically for encrypting partitions with data on them, as TrueCrypt format has been originally meant for creation of empty volumes. That move allowed for an increase in DiskCryptor's stability, eliminated many problems associated with file systems, and created an optimal format for further development of the program.</p></td>
</tr>
<tr class="even">
<td><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Program Features</p>
</h2></td>
</tr>
<tr class="odd">
<td><ul>
<li><strong>Support of <a href="https://en.wikipedia.org/wiki/Advanced_Encryption_Standard">AES</a>, <a href="https://en.wikipedia.org/wiki/Twofish">Twofish</a>, <a href="https://en.wikipedia.org/wiki/Serpent_(cipher)">Serpent</a> encryption algorithms</strong>, including their combinations.
<ul>
<li>Transparent encryption of disk partitions.</li>
<li>Full support for dynamic disks.</li>
<li>Support for disk devices with large sector size (important for <a href="https://en.wikipedia.org/wiki/RAID">hardware RAID</a> operation).</li>
</ul></li>
<li><strong>High performance</strong>, comparable to efficiency of a non-encrypted system.
<ul>
<li>Support for hardware AES acceleration:
<ul>
<li>AES New Instructions set on recent <a href="http://software.intel.com/en-us/articles/intel-advanced-encryption-standard-instructions-aes-ni">Intel</a> and AMD CPUs;</li>
<li><a href="http://www.via.com.tw/en/initiatives/padlock/hardware.jsp">PadLock extensions</a> on VIA processors.</li>
</ul></li>
<li>Support for the SSD <a href="https://en.wikipedia.org/wiki/Trim_(computing)">TRIM</a> extension.</li>
</ul></li>
<li><strong>Broad choice in configuration of booting</strong> an encrypted OS. Support for various multi-boot options.
<ul>
<li>Full compatibility with third party boot loaders (<a href="https://en.wikipedia.org/wiki/LILO_(boot_loader)">LILO</a>, <a href="https://en.wikipedia.org/wiki/GNU_GRUB">GRUB</a>, etc.).</li>
<li>Encryption of system and bootable partitions with pre-boot authentication.</li>
<li>Option to place boot loader on external media and to authenticate using the key media.</li>
<li>Support for key files.</li>
</ul></li>
<li><strong>Full support for external storage devices</strong>.
<ul>
<li>Option to create encrypted CD and DVD disks.</li>
<li>Full support for encryption of external USB storage devices.</li>
<li>Automatic mounting of disk partitions and external storage devices.</li>
</ul></li>
<li>Support for hotkeys and optional command-line interface (CLI).</li>
<li><strong>Open license</strong> <a href="https://en.wikipedia.org/wiki/GNU_General_Public_License">GNU GPLv3</a>.</li>
</ul></td>
</tr>
<tr class="even">
<td><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Supported OS</p>
</h2></td>
</tr>
<tr class="odd">
<td><table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 2%" />
<col style="width: 2%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Operating System</p></th>
<th style="text-align: left;"><p>Service Pack</p></th>
<th style="text-align: left;"><p>Bitness</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Windows</p></td>
<td style="text-align: left;"><p>2000*</p></td>
<td style="text-align: left;"><p>SP0-SP4</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>XP</p></td>
<td style="text-align: left;"><p>SP0-SP3</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Server 2003</p></td>
<td style="text-align: left;"><p>SP0-SP2</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Vista</p></td>
<td style="text-align: left;"><p>SP0-SP2</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Server 2008</p></td>
<td style="text-align: left;"><p>SP0-SP2</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>7</p></td>
<td style="text-align: left;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Server 2008 R2</p></td>
<td style="text-align: left;"></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>8, 8.1</p></td>
<td style="text-align: left;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Server 2012</p></td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>
<p><br />
</p>
<div style="font-size:85%;">
<p>* Supported by DiskCryptor =&lt;0.9.</p>
</div></td>
</tr>
</tbody>
</table></td>
<td><table>
<thead>
<tr class="header">
<th><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Current Version</p>
</h2></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><table style="width:10%;">
<colgroup>
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 2%" />
<col style="width: 1%" />
<col style="width: 1%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><span style="color:silver">Version</span></p></td>
<td><p><span style="color:silver">Status</span></p></td>
<td><p><span style="color:silver">Date</span></p></td>
<td></td>
<td style="text-align: center;"><div style="border:2px outset #cccccc; background:#dddddd; margin:5px; padding:5px; white-space:nowrap;">
<p><span style="padding-left:5px; font-size:130%; font-weight:bold;"><a href="Downloads" title="wikilink">Download</a></span></p>
</div></td>
</tr>
<tr class="even">
<td><p>1.1.846.118</p></td>
<td><p>Stable</p></td>
<td><p>09.07.2014</p></td>
<td></td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td><p><em><a href="https://diskcryptor.net/forum/index.php?topic=5424">Forum thread</a></em></p></td>
<td></td>
<td></td>
<td></td>
<td style="text-align: center;"></td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td><p><strong>Features are <span style="color:red">NOT supported</span> when encrypting system/boot partitions</strong>:</p>
<ul>
<li>UEFI/. Change UEFI to Legacy BIOS and convert GPT to .</li>
<li>National symbols in password. If your keyboard has QWERTZ or AZERTY layout, then you can use symbols only from the following sets: [a-z][A-Z][0-9].</li>
<li>Conversion into a dynamic disk. System will not boot after the conversion.</li>
</ul></td>
</tr>
<tr class="odd">
<td><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Performance</p>
</h2></td>
</tr>
<tr class="even">
<td><p>Cryptographic Algorithms for the x86 version are implemented in Assembly Language, and the implementation has maximum number of optimizations for the Intel Core i5-i7 processors, while still performing sufficiently fast on any other processors as well. Almost all possible enhancements to improve the performance have been applied, and in particular, - the AES algorithm code is being dynamically generated, with the optimization made for the usage of a particular key. On multiprocessor systems encryption operations can run in parallel, where DiskCryptor automatically chooses optimal parallel mode based on system configuration. DiskCryptor also is able to make use of hardware cryptography extensions, if your CPU supports them. <a href="Benchmark" title="wikilink">DiskCryptor vs TrueCrypt Encryption Benchmark</a>.</p>
<p>On the Intel Core 2 Quad Q6600 CPU, data encryption speed amounts to 104 MB/s per core. The maximum speed of reading the data from a single hard disk equals to 80 MB/s so it can work with up to 5 different disks without loss of performance, when using the aforementioned type of processor. In case if your disks are not operating under a constant high load, then it is possible to work with even higher number of disks, and on a weaker system, without losing the performance.</p></td>
</tr>
<tr class="odd">
<td><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Notable Usage Characteristics</p>
</h2></td>
</tr>
<tr class="even">
<td><p>For user's convenience, DiskCryptor's driver caches entered passwords in the kernel memory, and automatically chooses the appropriate password during the volume mount. If the right password is not detected, the program then brings up the dialogue window to ask for it. The passwords are cached in the non-swap memory and do not get into the page-file. Cached passwords can be erased via  or you can switch off this feature in the program settings.</p>
<p>External USB flash drives or any other removable volumes will be mounted automatically. DiskCryptor's files are required only to install the program and manage encrypted volumes and are not necessary for a day-to-day use. If all your partitions are encrypted with the same password it is required to enter it only once during the boot time.</p></td>
</tr>
<tr class="odd">
<td><h2 style="background: #f6f6ff; font-size: 120%; font-weight: bold; border: 1px #a3bfb1 solid; margin: 0; padding: 0.2em 0.4em; text-align: left;">
<p>Security</p>
</h2></td>
</tr>
<tr class="even">
<td><p>DiskCryptor supports AES-256, Twofish and Serpent encryption algorithms. Extra cautions users can also choose to use a combination of cascaded algorithms, which would keep data safe even in case if one of the algorithms would be broken. The encryption key is randomly generated and is stored in an encrypted form, in the first sector of a volume. The guarantee of a safe cryptographic algorithm implementations, is that they are verified by a built-in test according to official test vectors, and open source code assures that no backdoors are present in the program.</p>
<p>The source code of each release is signed with author's PGP key, which excludes the possibility of a modified code being distributed as a part of this project. The author of the program can guarantee the absence of backdoors only in the official, signed with the PGP key, program releases. The quality and the security of any outside modification or a derivative work cannot be guaranteed, and no complaints are accepted.</p>
<p><strong>See also</strong>:</p>
<ul>
<li><a href="CryptoUsageRisks" title="wikilink">Risks of using cryptographic software and possible ways of data leaks</a></li>
<li><a href="https://en.wikipedia.org/wiki/Comparison_of_disk_encryption_software">Comparison of disk encryption software</a></li>
</ul></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><div style="font-size:150%; margin: 0; padding: 0.1em;">
<p>Contact details</p>
</div></td>
</tr>
</tbody>
</table></td>
<td><p>Please use this email address for contact: <a href="mailto:ntldr@diskcryptor.net">ntldr@diskcryptor.net</a><br />
If possible, please use secure communication by downloading PGP key <a href="https://diskcryptor.net/storage/new_key.asc">&lt;0x1B6A24550F33E44A&gt;</a> from key server.<br />
Key fingerprint: &lt;<strong>8B69 7E90 7B3D E193 E8E9 B9FE 1B6A 2455 0F33 E44A</strong>&gt;</p></td>
</tr>
</tbody>
</table>

\_\_NOTOC\_\_
