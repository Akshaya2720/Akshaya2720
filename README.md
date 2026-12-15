name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"

  workflow_dispatch:

  push:
    branches:
      - main
    paths:
      - ".github/workflows/snake.yml"

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:

      - name: Generate Contribution Snake
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: Akshaya2720

          outputs: |
            dist/github-snake.svg?color_snake=#795A91&color_dots=#ebedf0,#e9a8a0,#c69bcf,#795a91,#241b35
            dist/github-snake-dark.svg?palette=github-dark&color_snake=#e9a8a0&color_dots=#161b22,#443350,#795a91,#c69bcf,#e9a8a0

      - name: Publish Animation
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
