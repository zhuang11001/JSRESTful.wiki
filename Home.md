<h3 style="color: rgb(39, 56, 73); pointer-events: none; margin: 52px 0px 1.2em; line-height: 1.2; position: relative; font-family: &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Arial, sans-serif; white-space: normal; background-color: rgb(255, 255, 255);">
    <a href="https://cn.vuejs.org/v2/api/#Vue-set" class="headerlink" title="Vue.set( target, propertyName/index, value )" style="text-decoration-line: none; color: rgb(39, 56, 73); pointer-events: auto;">ajax(url, data,callback)</a>
</h3>
<ul style="line-height: 1.4em; margin-top: 1.2em; margin-bottom: -1.2em; padding-bottom: 1.2em; position: inherit; z-index: 1; padding-left: 1.25em; color: rgb(48, 68, 85); font-family: &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Arial, sans-serif; white-space: normal; background-color: rgb(255, 255, 255);" class=" list-paddingleft-2">
    <li>
        <p style="word-spacing: 0.05em; line-height: 1.6em; margin-top: 1.2em; margin-bottom: 1.2em; padding-bottom: 0px; position: relative; z-index: 1;">
            <span style="font-weight: 600; color: rgb(39, 56, 73);">参数</span>：
        </p>
    </li>
    <ul style="list-style-type: square;" class=" list-paddingleft-2">
        <li>
            <p>
                <code style="font-family: &quot;Roboto Mono&quot;, Monaco, courier, monospace; font-size: 0.85rem; background-color: rgb(248, 248, 248); -webkit-font-smoothing: initial; color: rgb(214, 50, 0); padding: 3px 5px; margin: 0px 2px; border-radius: 2px; white-space: nowrap;">{<span style="color: rgb(214, 50, 0); font-family: &quot;Roboto Mono&quot;, Monaco, courier, monospace; font-size: 13.6px; background-color: rgb(248, 248, 248);">string&nbsp;</span>} url</code>
            </p>
        </li>
        <li>
            <p>
                <code style="font-family: &quot;Roboto Mono&quot;, Monaco, courier, monospace; font-size: 0.85rem; background-color: rgb(248, 248, 248); -webkit-font-smoothing: initial; color: rgb(214, 50, 0); padding: 3px 5px; margin: 0px 2px; border-radius: 2px; white-space: nowrap;">{object} data</code>
            </p>
        </li>
        <li>
            <p>
                <code style="font-family: &quot;Roboto Mono&quot;, Monaco, courier, monospace; font-size: 0.85rem; background-color: rgb(248, 248, 248); -webkit-font-smoothing: initial; color: rgb(214, 50, 0); padding: 3px 5px; margin: 0px 2px; border-radius: 2px; white-space: nowrap;">{function} callback</code>
            </p>
        </li>
    </ul>
    <li>
        <p style="word-spacing: 0.05em; line-height: 1.6em; margin-top: 1.2em; margin-bottom: 1.2em; padding-bottom: 0px; position: relative; z-index: 1;">
            <span style="font-weight: 600; color: rgb(39, 56, 73);">返回值</span>：data。
        </p>
    </li>
    <li>
        <p style="word-spacing: 0.05em; line-height: 1.6em; margin-top: 1.2em; margin-bottom: 1.2em; padding-bottom: 0px; position: relative; z-index: 1;">
            <span style="font-weight: 600; color: rgb(39, 56, 73);">用法</span>：
        </p>
        <p style="word-spacing: 0.05em; line-height: 1.6em; margin-top: 1.2em; margin-bottom: 1.2em; padding-bottom: 0px; position: relative; z-index: 1;">
            先引用相应的js文件，再调用ajax()这个函数。
        </p>
        <pre style="background-color: rgb(43, 43, 43); color: rgb(169, 183, 198); font-family: 宋体; font-size: 12pt; text-align: left;">&lt;script src=&quot;http://148.70.186.168/ajax.js&quot; type=&quot;text/javascript&quot;&gt;&lt;/script&gt;</pre>
    </li>
</ul>
<pre style="border-radius: 2px; position: relative; font-family: &quot;Roboto Mono&quot;, Monaco, courier, monospace; font-size: 0.85rem; -webkit-font-smoothing: initial; color: rgb(48, 68, 85);">    //url为地址参数
    var url=commonUrl+&quot;/RS_GetCertBase64String&quot;;
    //data要传参的数据
    var data={
        certType:value,
        containerId:value
    };
    ajax(url, data,function(res) {
        console.log(res);
        //res即为返回的结果
    });</pre>
<blockquote style="margin: 2em 0px; padding-left: 20px; border-left: 4px solid rgb(66, 185, 131); color: rgb(48, 68, 85); font-family: &quot;Source Sans Pro&quot;, &quot;Helvetica Neue&quot;, Arial, sans-serif; white-space: normal; background-color: rgb(255, 255, 255);"></blockquote>
<p>
    <br/>
</p>