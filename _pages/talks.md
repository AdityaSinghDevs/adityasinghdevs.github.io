---
title: "Talks"
layout: gridlay
description: "TODO: Remove noindex when content is real. Placeholder talks page for Aditya Pratap Singh."
sitemap: false
permalink: /talks/
---

<!-- TODO: remove noindex when content is real -->
<meta name="robots" content="noindex, follow">

<style>
.btn{
    margin-bottom:5px;
    padding-top:1px;
    padding-bottom:1px;
    padding-left:15px;
    padding-right:15px;
}
.jumbotron{
    padding:3%;
    padding-bottom:10px;
    padding-top:10px;
    margin-top:10px;
    margin-bottom:30px;
}
</style>

<div class="jumbotron">
### Invited talks
{% bibliography --query @incollection[keywords ^= invited] %}
</div>

<div class="jumbotron">
### Regular talks
{% bibliography --query @incollection[keywords != invited] %}
</div>
