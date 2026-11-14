# Portfolio

## Description

My portfolio web site.

## Requirement

- Visual Studio Code
  - Live Server
  - Live Sass Compiler
  - Prettier - Code formatter

## Install

Fork and clone this repository.

```
$ git clone git@github.com:yourname/portfolio.git
```

## Usage

To serve development, 

```
$ npx webpack serve --mode development
```

To build for production,

```
$ npx webpack --mode production
```

## Deploy Flow

```mermaid
flowchart LR
  Dev(["git push master"]) --> WB["Cloudflare Workers Builds<br/>設定はダッシュボード側"]
  WB --> Build["webpack ビルド<br/>npm run build → dist/<br/>※ビルドコマンドは未確認"]
  Build --> Worker["Cloudflare Workers<br/>portfolio"]
```

## Contribution

1. Fork this repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create new Pull Request

## License

MIT License

## Author

[minato](https://blog.minatoproject.com/)
