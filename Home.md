<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">

<html>

    <head>

        <meta http-equiv="content-type" content="text/html; charset=utf-8" />
        <title></title>
        <meta name="generator" content="LibreOffice 4.3.1.2 (Linux)" />
        <meta name="created" content="00:00:00" />
        <meta name="changed" content="00:00:00" />

        <style type="text/css">
            body, div, table, thead, tbody, tfoot, tr, th, td, p {
                font-family:"Liberation Sans";
                font-size:x-small
            }
        </style>

    </head>

    <body>
        <table cellspacing="0" border="0">
            <colgroup width="614"></colgroup>
            <colgroup width="277"></colgroup>
            <colgroup width="444"></colgroup>
            <colgroup width="338"></colgroup>
            <colgroup width="43"></colgroup>
            <colgroup width="23"></colgroup>
            <colgroup width="36"></colgroup>
            <tr>
                <td height="17" align="left">&lt;!-তারুণ্যের কণ্ঠস্বর Analytics --&gt;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">&lt;script&gt;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">/**</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* Creates a তারুণ্যের কণ্ঠস্বর global ga object and loads analy tics.js.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* Paramenters o</td>
                <td align="left">a</td>
                <td align="left">and m are all used internally. They could have been declared using 'var'</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* instead they are declared as parameters to save 4 bytes ('var ').</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">*</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {Window} i The global context object.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {Document} s The DOM document object.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {string} o Must be 'script'.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {string} g URL of the তারুণ্যের কণ্ঠস্বর analytics.js script. Inherits protocol from page.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {string} r Global name of analytics object. Defaults to 'ga'.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {DOMElement?} a Async script tag.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">* @param {DOMElement?} m First script tag in document.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">*/</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">(function(i</td>
                <td align="left">s</td>
                <td align="left">o</td>
                <td align="left">g</td>
                <td align="left">r</td>
                <td align="left">a</td>
                <td align="left">m){</td>
            </tr>
            <tr>
                <td height="17" align="left">i['GoogleAnalyticsObject'] = r; // Acts as a pointer to support renaming.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">// Creates an initial ga() function. The queued commands will be executed once analytics.js loads.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">i[r] = i[r] || function() {</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">(i[r].q = i[r].q || []).push(arguments)</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">}</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">// Sets the time (as an integer) this tag was executed. Used for timing hits.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">i[r].l = 1 * new Date();</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">// Insert the script tag asynchronously. Inserts above current tag to prevent blocking in</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">// addition to using the async attribute.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">a = s.createElement(o)</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">m = s.getElementsBy Home(o)[0];</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">a.async = 1;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">a.src = g;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">m.parentNode.insertBefore(a</td>
                <td align="left">m)</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">})(window</td>
                <td align="left">document</td>
                <td align="left">'script'</td>
                <td align="left">'//www.tarunnerkonthossor-analytics.com/analytics.js'</td>
                <td align="left">'ga');</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">ga('create'</td>
                <td align="left">'UA-56201454-4'</td>
                <td align="left">'auto'); // Creates the tracker with default parameters.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">ga('send'</td>
                <td align="left">'pageview'); // Sends a pageview hit.</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">&lt;/script&gt;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
            <tr>
                <td height="17" align="left">&lt;!-- End তারুণ্যের কণ্ঠস্বর Analytics --&gt;</td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
                <td align="left">
                    <br>
                </td>
            </tr>
        </table>
        <!-- ************************************************************************** -->
    </body>

</html>
