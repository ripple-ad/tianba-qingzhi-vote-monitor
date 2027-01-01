# Tianba Qingzhi vote growth monitor

A small browser-based dashboard for recording vote-count snapshots from the Weibo page and calculating changes and estimated hourly growth.

## Data limitation

The supplied Weibo page does not expose a stable, unauthenticated data source that this static site can reliably access. Therefore, the dashboard does **not** claim to poll Weibo automatically: enter the displayed vote count after checking the source page. Snapshots are kept only in the current browser's `localStorage` and are not synced across devices.

## Publish

The GitHub Actions workflow deploys this static site to GitHub Pages whenever changes are pushed to `main`. Enable Pages for the repository with **Settings → Pages → Build and deployment → GitHub Actions** if it is not already enabled.

Source: <https://m.weibo.cn/c/wbox?id=6we38sv4dq&page=pages/namelist/namelistpower&src=share&s_channel=4&s_trans=hVontfbWUfeMRR7VvODzfw%3D%3D_s>
