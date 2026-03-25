# Travel Guide — 旅行攻略助手

A Claude Code skill for comprehensive travel planning — multi-platform research, real-time POI search via Google Maps API, transport planning, and itinerary generation.

## Install

### Via [skills.sh](https://skills.sh) (recommended)

```bash
npx skills add Mocooa/travel-guide
```

Supports Claude Code, Cursor, Windsurf, and 15+ agents.

### Manual install

```bash
git clone https://github.com/Mocooa/travel-guide.git ~/.claude/skills/travel-guide
```

## Prerequisites

### 1. Google Maps API Key (required)

The skill uses a bundled CLI tool (`gmap`) that calls Google Maps Places API for real-time POI data.

1. Get a Google Maps API key from [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Enable **Places API (New)** in your project
3. Add to your shell config (`~/.zshrc` or `~/.bashrc`):

```bash
export GMAP_API_KEY="your-api-key-here"
```

### 2. Install gmap CLI tool (required)

```bash
sudo cp scripts/gmap /usr/local/bin/gmap
sudo chmod +x /usr/local/bin/gmap
```

Or install from the repo directly:

```bash
curl -fsSL https://raw.githubusercontent.com/Mocooa/travel-guide/main/scripts/gmap \
  -o /usr/local/bin/gmap && chmod +x /usr/local/bin/gmap
```

Verify installation:

```bash
gmap types    # Should list all supported place types
```

### 3. opencli (optional, enhances multi-platform search)

[opencli](https://github.com/nicepkg/opencli) enables searching 小红书, B站, Reddit, etc.

```bash
npm install -g @jackwener/opencli
```

Requires Chrome extension — run `opencli doctor --live` for setup.

## Features

### 5 Working Modes

| Mode | Trigger | What it does |
|------|---------|-------------|
| **Explore** | "我刚到XX"、"帮我做个攻略" | Multi-platform deep research: 小红书 + B站 + Google + English blogs + real-time gmap data |
| **Nearby** | "附近有什么好吃的"、"推荐咖啡店" | Google Maps Places search with ratings, reviews, and opening hours |
| **Transport** | "从A怎么去B"、"船票怎么订" | Ferry/flight/bus comparison with booking platforms |
| **Itinerary** | "帮我排行程"、"我有5天" | Day-by-day itinerary based on your constraints |
| **Detail** | "这家店怎么样"、"值得去吗" | Deep dive on a single place with cross-platform reviews |

### gmap CLI Commands

```bash
gmap cafe                       # Nearby cafes (top 5 with review summaries)
gmap restaurant 800             # Restaurants within 800m
gmap detail "Graph Coffee"      # Deep info: hours, phone, full reviews
gmap search "best pad thai"     # Text search
gmap here 7.886,98.387 "Hotel"  # Set current location
gmap types                      # List all supported types
```

Supported types (Chinese/English): cafe/咖啡, restaurant/餐厅, bar/酒吧, attraction/景点, museum/博物馆, temple/寺庙, spa/按摩, hotel/酒店, supermarket/超市, pharmacy/药店, hospital/医院, bakery/面包, laundry/洗衣, bank/银行, atm, market...

### Multi-Platform Search Strategy

| Platform | Value |
|----------|-------|
| **小红书** | Real experiences from Chinese travelers, tips, scam warnings |
| **B站** | In-depth video guides, immersive previews |
| **Google CN** | 知乎/马蜂窝/穷游 aggregated guides |
| **Google EN** | Local perspective, practical info, professional travel blogs |
| **Google Maps API** | Real-time ratings, reviews, hours, exact locations |
| **Reddit** | Non-commercial deep discussions |

## Example Prompts

```
我刚到清迈，住在古城附近，帮我做个攻略
从曼谷怎么去象岛最方便
附近有什么好吃的泰北菜
我有5天时间在巴厘岛，帮我排行程
One Chun Restaurant 怎么样？值得去吗
```

## License

MIT
