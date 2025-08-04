<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100">Platform Support Matrix - Universal RNG Library</h1>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">🖥️ Comprehensive Platform Coverage</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Support Status Legend</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words">✅ <strong>Full Support</strong>: Thoroughly tested, optimal performance</li>
<li class="whitespace-normal break-words">🟡 <strong>Partial Support</strong>: Works with limitations or reduced performance</li>
<li class="whitespace-normal break-words">🔄 <strong>In Development</strong>: Actively being implemented</li>
<li class="whitespace-normal break-words">❌ <strong>Not Supported</strong>: Not compatible or not planned</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">🏗️ Operating Systems</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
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

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">📞 Platform-Specific Support</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Getting Help by Platform</h3>
<h4 class="text-base font-bold text-text-100 mt-1">Windows Issues</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>GitHub Issues</strong>: Tag with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">platform:windows</code></li>
<li class="whitespace-normal break-words"><strong>Common Solutions</strong>: Check troubleshooting guide first</li>
<li class="whitespace-normal break-words"><strong>MSVC Specific</strong>: Include compiler version and build log</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1">Linux Issues</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>GitHub Issues</strong>: Tag with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">platform:linux</code></li>
<li class="whitespace-normal break-words"><strong>Distribution Specific</strong>: Include distro and version</li>
<li class="whitespace-normal break-words"><strong>Compiler Problems</strong>: Include <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">gcc --version</code> output</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1">macOS Issues</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>GitHub Issues</strong>: Tag with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">platform:macos</code></li>
<li class="whitespace-normal break-words"><strong>Architecture Specific</strong>: Specify Intel vs Apple Silicon</li>
<li class="whitespace-normal break-words"><strong>Xcode Problems</strong>: Include Xcode and command line tools version</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Contributing Platform Support</h3>
<h4 class="text-base font-bold text-text-100 mt-1">Adding New Platform Support</h4>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>Fork repository</strong> and create platform branch</li>
<li class="whitespace-normal break-words"><strong>Add platform detection</strong> in CMake files</li>
<li class="whitespace-normal break-words"><strong>Implement SIMD support</strong> for platform architecture</li>
<li class="whitespace-normal break-words"><strong>Add CI integration</strong> if possible</li>
<li class="whitespace-normal break-words"><strong>Submit PR</strong> with platform documentation</li>
</ol>
<h4 class="text-base font-bold text-text-100 mt-1">Platform Maintainership</h4>
<p class="whitespace-normal break-words">Interested in maintaining a specific platform? Contact maintainers about:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words">Regular testing and issue triage</li>
<li class="whitespace-normal break-words">Platform-specific optimization</li>
<li class="whitespace-normal break-words">Documentation updates</li>
<li class="whitespace-normal break-words">User support</li>
</ul>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">📋 Platform Selection Guide</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">For Maximum Performance</h3>
<p class="whitespace-normal break-words"><strong>Intel Skylake+ with Linux + GCC 11</strong>: Peak SIMD performance, best optimization</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">For Development</h3>
<p class="whitespace-normal break-words"><strong>Any modern platform</strong>: All major platforms supported for development</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">For Production Deployment</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>Linux servers</strong>: Best performance and stability</li>
<li class="whitespace-normal break-words"><strong>Windows servers</strong>: Good performance with MSVC</li>
<li class="whitespace-normal break-words"><strong>Cloud platforms</strong>: Excellent on AWS, Azure, GCP</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">For Embedded/Edge</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7">
<li class="whitespace-normal break-words"><strong>ARM64 Linux</strong>: Good performance with NEON (in development)</li>
<li class="whitespace-normal break-words"><strong>x86-64 embedded</strong>: Full AVX2 support available</li>
</ul>
<p class="whitespace-normal break-words"><em>Choose your platform based on performance requirements, development environment, and deployment constraints. The library adapts to provide optimal performance on each supported platform.</em></p><!--EndFragment-->
</body>
</html>