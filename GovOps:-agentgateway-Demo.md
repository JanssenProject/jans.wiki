<p data-start="69" data-end="99" class="PDq2pG_selectionAnchorContainer">The key architectural move is:<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></p>
<blockquote data-start="101" data-end="255">
<p data-start="103" data-end="255"><strong data-start="103" data-end="255">Do not infer the capability from the CEL expression. Derive the capability from the enforcement point. Treat CEL as a constraint on that capability.</strong></p>
</blockquote>
<p data-start="257" data-end="301">In other words, when agentgateway evaluates:</p>
<pre class="overflow-visible! px-0!" data-start="303" data-end="334"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>jwt.role == "admin"</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="336" data-end="439">the expression does not tell us what capability is being governed. But the surrounding code often does:</p>
<pre class="overflow-visible! px-0!" data-start="441" data-end="552"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>action   = tools/call
resource = mcp://github/tool/delete_repository
context  = jwt.role == "admin"</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="554" data-end="603">That is exactly where I would patch agentgateway.</p>
<h2 data-section-id="1hspe93" data-start="605" data-end="641">1. MCP is the best place to start</h2>
<p data-start="643" data-end="685">MCP is almost already a capability system.</p>
<p data-start="687" data-end="746">Agentgateway defines authorization resources explicitly as:</p>
<ul data-start="748" data-end="789">
<li data-section-id="186mhio" data-start="748" data-end="756">
<code data-start="750" data-end="756">Tool</code>
</li>
<li data-section-id="bqxeuk" data-start="757" data-end="767">
<code data-start="759" data-end="767">Prompt</code>
</li>
<li data-section-id="lhre8y" data-start="768" data-end="780">
<code data-start="770" data-end="780">Resource</code>
</li>
<li data-section-id="186wm85" data-start="781" data-end="789">
<code data-start="783" data-end="789">Task</code>
</li>
</ul>
<p data-start="791" data-end="860">Each has a <code data-start="802" data-end="810">target</code> and <code data-start="815" data-end="821">name</code>. <span class="contents" data-content-reference-start="823" data-content-reference-end="852"></span></p>
<p data-start="862" data-end="993">More importantly, at runtime agentgateway knows the MCP <strong data-start="918" data-end="935">method/action</strong> at exactly the same point it knows the resolved resource.</p>
<p data-start="995" data-end="1168">For <code data-start="999" data-end="1011">tools/call</code>, it resolves the multiplexed tool into <code data-start="1051" data-end="1072">service_name + tool</code>, records it in telemetry, and then invokes authorization. <span class="contents" data-content-reference-start="1123" data-content-reference-end="1155"></span></p>
<p data-start="1170" data-end="1192">So this is definitive:</p>
<pre class="overflow-visible! px-0!" data-start="1194" data-end="1269"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>action:   tools/call
resource: mcp://{service_name}/tool/{tool}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1271" data-end="1280">Likewise:</p>
<pre class="overflow-visible! px-0!" data-start="1282" data-end="1396"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>prompts/get
    → mcp://{service}/prompt/{prompt}

resources/read
    → mcp://{service}/resource/{uri}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1398" data-end="1632">The source literally passes these method constants into <code data-start="1454" data-end="1476">authorize_with_ctx()</code> immediately alongside the <code data-start="1503" data-end="1517">ResourceType</code>. <span class="contents" data-content-reference-start="1506" data-content-reference-end="1536"></span> <span class="contents" data-content-reference-start="1537" data-content-reference-end="1568"></span> <span class="contents" data-content-reference-start="1569" data-content-reference-end="1601"></span></p>
<p data-start="1634" data-end="1701">That's about as clean an action/resource pair as you could ask for.</p>
<h2 data-section-id="4s1tav" data-start="1703" data-end="1777">2. There are actually more MCP capabilities than the RBAC model exposes</h2>
<p data-start="1779" data-end="1810">This is especially interesting.</p>
<p data-start="1812" data-end="1956">Today agentgateway authorizes resources primarily according to resource identity. But the surrounding MCP protocol gives us a richer <strong data-start="1945" data-end="1955">action</strong>.</p>
<p data-start="1958" data-end="2021">For the same MCP resource URI, agentgateway separately handles:</p>
<pre class="overflow-visible! px-0!" data-start="2023" data-end="2091"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>resources/read
resources/subscribe
resources/unsubscribe</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2093" data-end="2231">The subscribe and unsubscribe paths call the same <code data-start="2143" data-end="2173">authorize_resource_request()</code> function currently. <span class="contents" data-content-reference-start="2163" data-content-reference-end="2195"></span></p>
<p data-start="2233" data-end="2337">So GovOps-style capability observability would reveal something the present policy abstraction obscures:</p>
<pre class="overflow-visible! px-0!" data-start="2339" data-end="2440"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>read        : customer://1234
subscribe   : customer://1234
unsubscribe : customer://1234</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2442" data-end="2486">Same resource. Three different capabilities.</p>
<p data-start="2488" data-end="2549">Tasks are even clearer. The same <code data-start="2521" data-end="2527">Task</code> resource is used for:</p>
<pre class="overflow-visible! px-0!" data-start="2551" data-end="2598"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>tasks/get
tasks/update
tasks/cancel</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2600" data-end="2718">and all three currently go through the same <code data-start="2644" data-end="2670">authorize_task_request()</code> function. <span class="contents" data-content-reference-start="2645" data-content-reference-end="2675"></span></p>
<p data-start="2720" data-end="2854">That is a very strong demo of why <strong data-start="2754" data-end="2817">action-resource should be a first-class observable property</strong>, independent of the policy language.</p>
<h3 data-section-id="13j53m6" data-start="2856" data-end="2885">MCP capability candidates</h3>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Action | Resource
-- | --
tools/call | mcp-tool:{server}/{tool}
prompts/get | mcp-prompt:{server}/{prompt}
resources/read | mcp-resource:{server}/{uri}
resources/subscribe | mcp-resource:{server}/{uri}
resources/unsubscribe | mcp-resource:{server}/{uri}
tasks/get | mcp-task:{server}/{task}
tasks/update | mcp-task:{server}/{task}
tasks/cancel | mcp-task:{server}/{task}
completion/complete | referenced prompt/resource

</div></div>
<p data-start="10008" data-end="10027">Clicking one shows:</p>
<pre class="overflow-visible! px-0!" data-start="10029" data-end="10240"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Capability
tools/call : github/delete_repository

Observed decisions
Allow: 1
Deny: 6

Policies encountered
mcp-admin-policy
jwt-authentication
github-rate-limit

Principals
alice
agent://release-bot</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10242" data-end="10294">That makes the proposition instantly understandable:</p>
<blockquote data-start="10296" data-end="10398">
<p data-start="10298" data-end="10398"><strong data-start="10298" data-end="10398">Agentgateway already governs capabilities. It just doesn't name and expose them as capabilities.</strong></p>
</blockquote>
<hr data-start="10400" data-end="10403">
<h2 data-section-id="n5smz2" data-start="10405" data-end="10458">One implementation detail I would be careful about</h2>
<p data-start="10460" data-end="10519">Don't put every raw resource identifier into metric labels.</p>
<p data-start="10521" data-end="10767">The agentgateway developers already recognize this problem. Its MCP telemetry deliberately omits task IDs from metric resource names because task IDs are unique and would create unbounded label cardinality. <span class="contents" data-content-reference-start="10641" data-content-reference-end="10672"></span></p>
<p data-start="10769" data-end="10772">So:</p>
<p data-start="10774" data-end="10816"><strong data-start="10774" data-end="10790">Traces/logs:</strong> full capability identity.</p>
<p data-start="10818" data-end="10858"><strong data-start="10818" data-end="10830">Metrics:</strong> bounded dimensions such as:</p>
<pre class="overflow-visible! px-0!" data-start="10860" data-end="10908"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>action
resource_type
target
decision</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10910" data-end="10975">and selectively tool/model names where cardinality is controlled.</p>
<p data-start="10977" data-end="11058">That also argues for a stable <code data-start="11007" data-end="11022">capability_id</code> that can later map to ACC metadata.</p>