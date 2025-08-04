<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Platform Support Matrix - Universal RNG Library</h1>
<h2>🖥️ Comprehensive Platform Coverage</h2>
<h3>Support Status Legend</h3>
<ul>
<li>✅ <strong>Full Support</strong>: Thoroughly tested, optimal performance</li>
<li>🟡 <strong>Partial Support</strong>: Works with limitations or reduced performance</li>
<li>🔄 <strong>In Development</strong>: Actively being implemented</li>
<li>❌ <strong>Not Supported</strong>: Not compatible or not planned</li>
</ul>
<h2>🏗️ Operating Systems</h2>

Operating System | Version | Status | SIMD Support | Notes
-- | -- | -- | -- | --
Windows | 10/11 x64 | ✅ Full | AVX2, SSE4.2 | MSVC 2019+, MinGW64
Windows | 10/11 ARM64 | 🟡 Partial | NEON (limited) | Future ARM development
Linux | Ubuntu 18.04+ | ✅ Full | AVX2, AVX-512* | GCC 7+, Clang 5+
Linux | CentOS 7+ | ✅ Full | AVX2, SSE4.2 | RHEL compatible
Linux | Debian 10+ | ✅ Full | AVX2, SSE4.2 | Stable and testing
Linux | Arch Linux | ✅ Full | AVX2, AVX-512* | Rolling release
Linux | ARM64/aarch64 | 🔄 In Dev | NEON | Raspberry Pi 4+, server
macOS | 10.15+ Intel | ✅ Full | AVX2, SSE4.2 | Xcode 11+
macOS | 11+ Apple Silicon | 🟡 Partial | NEON (limited) | M1/M2 native building
FreeBSD | 12+ | 🔄 In Dev | AVX2 | Community contributions
OpenBSD | 7+ | 🔄 In Dev | SSE4.2 | Community contributions


<h2>📞 Platform-Specific Support</h2>
<h3>Getting Help by Platform</h3>
<h4>Windows Issues</h4>
<ul>
<li><strong>GitHub Issues</strong>: Tag with <code>platform:windows</code></li>
<li><strong>Common Solutions</strong>: Check troubleshooting guide first</li>
<li><strong>MSVC Specific</strong>: Include compiler version and build log</li>
</ul>
<h4>Linux Issues</h4>
<ul>
<li><strong>GitHub Issues</strong>: Tag with <code>platform:linux</code></li>
<li><strong>Distribution Specific</strong>: Include distro and version</li>
<li><strong>Compiler Problems</strong>: Include <code>gcc --version</code> output</li>
</ul>
<h4>macOS Issues</h4>
<ul>
<li><strong>GitHub Issues</strong>: Tag with <code>platform:macos</code></li>
<li><strong>Architecture Specific</strong>: Specify Intel vs Apple Silicon</li>
<li><strong>Xcode Problems</strong>: Include Xcode and command line tools version</li>
</ul>
<h3>Contributing Platform Support</h3>
<h4>Adding New Platform Support</h4>
<ol>
<li><strong>Fork repository</strong> and create platform branch</li>
<li><strong>Add platform detection</strong> in CMake files</li>
<li><strong>Implement SIMD support</strong> for platform architecture</li>
<li><strong>Add CI integration</strong> if possible</li>
<li><strong>Submit PR</strong> with platform documentation</li>
</ol>
<h4>Platform Maintainership</h4>
<p>Interested in maintaining a specific platform? Contact maintainers about:</p>
<ul>
<li>Regular testing and issue triage</li>
<li>Platform-specific optimization</li>
<li>Documentation updates</li>
<li>User support</li>
</ul>
<hr>
<h2>📋 Platform Selection Guide</h2>
<h3>For Maximum Performance</h3>
<p><strong>Intel Skylake+ with Linux + GCC 11</strong>: Peak SIMD performance, best optimization</p>
<h3>For Development</h3>
<p><strong>Any modern platform</strong>: All major platforms supported for development</p>
<h3>For Production Deployment</h3>
<ul>
<li><strong>Linux servers</strong>: Best performance and stability</li>
<li><strong>Windows servers</strong>: Good performance with MSVC</li>
<li><strong>Cloud platforms</strong>: Excellent on AWS, Azure, GCP</li>
</ul>
<h3>For Embedded/Edge</h3>
<ul>
<li><strong>ARM64 Linux</strong>: Good performance with NEON (in development)</li>
<li><strong>x86-64 embedded</strong>: Full AVX2 support available</li>
</ul>
<p><em>Choose your platform based on performance requirements, development environment, and deployment constraints. The library adapts to provide optimal performance on each supported platform.</em></p></body></html><!--EndFragment-->
</body>
</html>
