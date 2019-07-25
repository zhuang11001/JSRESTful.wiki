<h3 style="box-sizing: border-box; font-family: 微软雅黑; font-weight: 500; line-height: 1.5; color: rgb(51, 51, 51); margin: 10px 0px; font-size: 24px; padding: 0px; white-space: normal; background-color: rgb(255, 255, 255);">
    ajax(url, data,callback)
</h3>
<ul style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; margin-left: 20px; padding: 0px; color: rgb(51, 51, 51); font-family: 微软雅黑; font-size: 14px; white-space: normal; background-color: rgb(255, 255, 255);" class=" list-paddingleft-2">
    <li>
        <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
            参数：
        </p>
    </li>
    <ul style="list-style-type: square;" class=" list-paddingleft-2">
        <li>
            <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
                <code style="box-sizing: border-box; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 12.6px; padding: 3px 5px; color: rgb(199, 37, 78); background-color: rgb(241, 241, 241); border-radius: 3px; margin: 0px 3px; display: inline-block;">{string&nbsp;} url</code>
            </p>
        </li>
        <li>
            <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
                <code style="box-sizing: border-box; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 12.6px; padding: 3px 5px; color: rgb(199, 37, 78); background-color: rgb(241, 241, 241); border-radius: 3px; margin: 0px 3px; display: inline-block;">{object} data</code>
            </p>
        </li>
        <li>
            <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
                <code style="box-sizing: border-box; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 12.6px; padding: 3px 5px; color: rgb(199, 37, 78); background-color: rgb(241, 241, 241); border-radius: 3px; margin: 0px 3px; display: inline-block;">{function} callback</code>
            </p>
        </li>
    </ul>
    <li>
        <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
            返回值：data。
        </p>
    </li>
    <li>
        <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
            用法：
        </p>
        <p style="box-sizing: border-box; margin-top: 10px; margin-bottom: 10px; padding: 0px; line-height: 1.5;">
            先引用相应的js文件，再调用ajax()这个函数。
        </p>
        <pre style="box-sizing: border-box; overflow: auto; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; padding: 0px; margin-top: 10px; margin-bottom: 10px; line-height: 1.5; word-break: break-all; word-wrap: break-word; background-color: rgb(245, 245, 245); border: 1px solid rgb(204, 204, 204); border-radius: 4px;">&lt;script src=&quot;http://148.70.186.168/ajax.js&quot; type=&quot;text/javascript&quot;&gt;&lt;/script&gt;</pre>
    </li>
</ul>
<pre style="box-sizing: border-box; overflow: auto; font-family: Menlo, Monaco, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; padding: 0px; margin-top: 10px; margin-bottom: 10px; line-height: 1.5; color: rgb(51, 51, 51); word-break: break-all; word-wrap: break-word; background-color: rgb(245, 245, 245); border: 1px solid rgb(204, 204, 204); border-radius: 4px;">    //url为地址参数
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
<p>
    <br/>
</p>