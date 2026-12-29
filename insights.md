---
layout: default
title: 专业观点
---

<style>
    /* --- 专业观点页面的样式 --- */
.page-header {
    background: var(--dark-color);
    color: var(--light-color);
    text-align: center;
    padding: 60px 20px;
}
.page-header h1 {
    color: var(--light-color);
    font-size: 2.8em;
}
.blog-section {
    padding: 50px 0 70px;
}
.insights-tabs {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 36px;
}
.insights-tab-btn {
    padding: 10px 22px;
    border-radius: 999px;
    border: 1px solid #d5dde8;
    background: #ffffff;
    color: #334155;
    font-size: 0.95em;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
    display: inline-flex;
    align-items: center;
    gap: 6px;
}
.insights-tab-btn:hover {
    border-color: var(--primary-color);
    color: var(--primary-color);
}
.insights-tab-btn.active {
    background: var(--primary-color);
    border-color: var(--primary-color);
    color: #ffffff;
    box-shadow: 0 4px 12px rgba(0, 86, 179, 0.22);
}
.insights-tab-count {
    font-size: 0.82em;
    opacity: 0.85;
    padding: 1px 7px;
    border-radius: 999px;
    background: rgba(15, 23, 42, 0.08);
}
.insights-tab-btn.active .insights-tab-count {
    background: rgba(255, 255, 255, 0.22);
}
.post-card-top-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
}
.post-category-badge {
    display: inline-block;
    font-size: 0.78em;
    font-weight: 600;
    padding: 3px 10px;
    border-radius: 4px;
    letter-spacing: 0.2px;
}
.badge-insight {
    background: rgba(0, 86, 179, 0.09);
    color: #0056b3;
}
.badge-weekly {
    background: rgba(186, 154, 62, 0.16);
    color: #8a6d1c;
}
.insights-empty-state {
    display: none;
    text-align: center;
    padding: 60px 20px;
    color: #64748b;
    background: #ffffff;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}
.blog-grid {
    display: grid;
    /* Use repeat(auto-fit, ...) for a responsive grid with consistent width */
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 30px;
    align-items: stretch;
}
.post-card {
    background: #fff;
    border-radius: 8px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.08);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    padding: 0;
    min-height: 320px;
    height: auto;
}
.post-card-image {
    position: static;
    width: 100%;
    height: 185px;
    background-size: cover;
    background-position: center;
    border-radius: 0;
}
.post-card-content {
    padding: 24px;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
}
.post-meta {
    color: #888;
    font-size: 0.86em;
    margin-bottom: 0;
}
.post-card h3 {
    margin-top: 0;
    margin-bottom: 15px;
}
.post-card h3 a {
    text-decoration: none;
    color: var(--dark-color);
    font-size: 1.3em;
}
.post-card h3 a:hover {
    color: var(--primary-color);
}
.post-excerpt {
    color: #555;
    flex-grow: 1;
    margin-bottom: 20px;
    display: -webkit-box;
    /* This will truncate the text to fit within the card height */
    -webkit-line-clamp: 5;
    -webkit-box-orient: vertical;
    overflow: hidden;
    text-overflow: ellipsis;
}
.read-more-link {
    text-decoration: none;
    color: var(--primary-color);
    font-weight: bold;
    align-self: flex-start;
}

        /* --- START: 移动端汉堡菜单按钮 --- */
        .nav-toggle {
            display: none; /* 默认隐藏 */
            background: none;
            border: none;
            cursor: pointer;
            padding: 10px;
        }
        .nav-toggle .hamburger {
            display: block;
            width: 25px;
            height: 2px;
            background-color: var(--light-color);
            position: relative;
            transition: transform 0.3s ease;
        }
        .nav-toggle .hamburger::before,
        .nav-toggle .hamburger::after {
            content: '';
            position: absolute;
            left: 0;
            width: 100%;
            height: 2px;
            background-color: var(--light-color);
            transition: top 0.3s ease, bottom 0.3s ease, transform 0.3s ease;
        }
        .nav-toggle .hamburger::before { top: -8px; }
        .nav-toggle .hamburger::after { bottom: -8px; }
        .nav-open .nav-toggle .hamburger { transform: rotate(45deg); }
        .nav-open .nav-toggle .hamburger::before { top: 0; transform: rotate(90deg); }
        .nav-open .nav-toggle .hamburger::after { bottom: 0; transform: rotate(90deg); }
        /* --- END: 移动端汉堡菜单按钮 --- */

        /* --- START: 响应式适配 --- */
        @media (max-width: 992px) {
            .nav-toggle { display: block; z-index: 1001; }
            .navbar .container { flex-wrap: nowrap; }
            .nav-links {
                position: fixed;
                top: 0;
                right: 0;
                height: 100vh;
                width: 280px;
                background: var(--header-bg);
                flex-direction: column;
                align-items: flex-start;
                padding: 80px 30px 30px;
                transform: translateX(100%);
                transition: transform 0.3s ease-in-out;
            }
            .nav-open .nav-links { transform: translateX(0); }
            .nav-links > li { margin: 15px 0; width: 100%; }
            .nav-links a.nav-contact-btn { margin: 20px 0 0 0; text-align: center; display: block; }
            .dropdown-menu { position: static; display: none; background: #111; box-shadow: none; border-radius: 0; padding-left: 15px;}
            .dropdown:hover .dropdown-menu { display: block; }
        }

        @media (max-width: 768px) {
            h2 { font-size: 1.8em; }
            .hero { padding: 60px 20px; }
            .hero h1 { font-size: 2.2em; }
            .hero .subtitle { font-size: 1em; }
            .problem-section, .services-section, .how-we-work-section, .case-studies, .value-promise-section, .team-section, .final-cta { padding: 60px 0; }
            .services-section .grid, .case-studies .grid { grid-template-columns: 1fr; gap: 20px; }
            .workflow-container { flex-direction: column; align-items: center; gap: 30px; }
            .workflow-step { width: 80%; }
            .workflow-container::before { left: 50%; transform: translateX(-50%); top: 25px; bottom: 25px; width: 4px; height: auto; right: auto; }
            .main-partners-grid { grid-template-columns: 1fr; gap: 20px; }
            .partner-card .header { flex-direction: column; text-align: center; }
            .partner-card .header img { margin-right: 0; margin-bottom: 15px; }
            .logo-slider img { height: 45px; margin: 0 20px; }
        }
        /* --- END: 响应式适配 --- */
    
</style>

<main>
    <div class="page-header">
        <div class="container">
            <h1>专业观点</h1>
            <p>启坤专家团队的深度洞察与行业分析</p>
        </div>
    </div>

    <section class="blog-section">
        <div class="container">
            <div class="insights-tabs" role="tablist" aria-label="文章栏目筛选">
                <button type="button" class="insights-tab-btn active" data-tab="all" role="tab" aria-selected="true">
                    全部 <span class="insights-tab-count" id="count-all">0</span>
                </button>
                <button type="button" class="insights-tab-btn" data-tab="insight" role="tab" aria-selected="false">
                    深度观点 <span class="insights-tab-count" id="count-insight">0</span>
                </button>
                <button type="button" class="insights-tab-btn" data-tab="weekly" role="tab" aria-selected="false">
                    每周专利观察 <span class="insights-tab-count" id="count-weekly">0</span>
                </button>
            </div>

            <div class="blog-grid" id="insights-grid">
                {% assign pinned_posts = site.posts | where_exp: "post", "post.pinned == true" %}
                {% assign regular_posts = site.posts | where_exp: "post", "post.pinned != true" %}
                {% assign ordered_insight_posts = pinned_posts | concat: regular_posts %}
                {% for post in ordered_insight_posts %}
                {% assign is_weekly = false %}
                {% if post.category == '每周专利观察' or post.categories contains '每周专利观察' %}
                  {% assign is_weekly = true %}
                {% endif %}
                <article class="post-card{% if post.pinned == true %} is-pinned{% endif %}" data-category="{% if is_weekly %}weekly{% else %}insight{% endif %}">
                    {% if post.image %}
                    <div class="post-card-image" style="background-image: url('{{ post.image | relative_url }}');"></div>
                    {% endif %}
                    <div class="post-card-content">
                        <div class="post-card-top-meta">
                            <span style="display:inline-flex;align-items:center;gap:6px;flex-wrap:wrap;">
                            {% if post.pinned == true %}
                            <span class="post-category-badge badge-pinned">置顶</span>
                            {% endif %}
                            {% if is_weekly %}
                            <span class="post-category-badge badge-weekly">每周专利观察</span>
                            {% else %}
                            <span class="post-category-badge badge-insight">深度观点</span>
                            {% endif %}
                            </span>
                            <div class="post-meta">{{ post.date | date: "%Y年%m月%d日" }}</div>
                        </div>
                        <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
                        <p class="post-excerpt">{{ post.excerpt | strip_html | truncatewords: 50 }}</p>
                        <a href="{{ post.url | relative_url }}" class="read-more-link">阅读更多 →</a>
                    </div>
                </article>
                {% endfor %}
            </div>

            <div class="insights-empty-state" id="insights-empty">
                该栏目内容持续更新中，敬请期待。
            </div>
        </div>
    </section>
</main>

<script>
(function() {
    var tabs = document.querySelectorAll('.insights-tab-btn');
    var cards = Array.prototype.slice.call(document.querySelectorAll('#insights-grid .post-card'));
    var emptyEl = document.getElementById('insights-empty');
    var countAll = cards.length;
    var countWeekly = cards.filter(function(c) { return c.getAttribute('data-category') === 'weekly'; }).length;
    var countInsight = countAll - countWeekly;

    var elAll = document.getElementById('count-all');
    var elInsight = document.getElementById('count-insight');
    var elWeekly = document.getElementById('count-weekly');
    if (elAll) elAll.textContent = countAll;
    if (elInsight) elInsight.textContent = countInsight;
    if (elWeekly) elWeekly.textContent = countWeekly;

    function applyTab(tab) {
        var visible = 0;
        tabs.forEach(function(btn) {
            var active = btn.getAttribute('data-tab') === tab;
            btn.classList.toggle('active', active);
            btn.setAttribute('aria-selected', active ? 'true' : 'false');
        });
        cards.forEach(function(card) {
            var cat = card.getAttribute('data-category');
            var show = (tab === 'all' || cat === tab);
            card.style.display = show ? 'flex' : 'none';
            if (show) visible++;
        });
        if (emptyEl) emptyEl.style.display = visible === 0 ? 'block' : 'none';
    }

    tabs.forEach(function(btn) {
        btn.addEventListener('click', function() {
            var t = btn.getAttribute('data-tab');
            applyTab(t);
            if (window.history && window.history.replaceState) {
                var url = t === 'all' ? window.location.pathname : (window.location.pathname + '?tab=' + t);
                window.history.replaceState(null, '', url);
            }
        });
    });

    var params = new URLSearchParams(window.location.search);
    var initTab = params.get('tab');
    if (initTab === 'weekly' || initTab === 'insight') {
        applyTab(initTab);
    } else {
        applyTab('all');
    }
})();
</script>
