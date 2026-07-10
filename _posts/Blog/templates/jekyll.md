<%-*
let slug = await tp.system.prompt("URL用のファイル名を入力 (半角英数字)");
if (slug) {
    await tp.file.rename(tp.date.now("YYYY-MM-DD") + "-" + slug);
}
*-%>
---
layout: post
title: "<% await tp.system.prompt("記事のタイトルを入力 (日本語OK)") %>"
date: <% tp.date.now("YYYY-MM-DD HH:mm") %>
categories: []
tags: []
---