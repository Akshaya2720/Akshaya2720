name: Generate Snake Animation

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
            dist/github-snake.svg?color_snake=%23795A91&color_dots=%23ebedf0,%23e9a8a0,%23c69bcf,%23795a91,%23241b35
            dist/github-snake-dark.svg?palette=github-dark&color_snake=%23e9a8a0&color_dots=%23161b22,%23443350,%23795a91,%23c69bcf,%23e9a8a0

      - name: Publish Snake Animation
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
