<script>
    // CSS
    import normalize from './css/normalize.css';
    import postmedia from './css/postmedia.css';
    import colours from './css/colors.css';
    import fonts from './css/fonts.css';
    import css from './css/main.css';

    // IMAGES
    import gfx from '/images/map.jpg';

    // SET CHART HEIGH & URL HERE...
    const chartId01 = '26874204';
    const chartId02 = '26874251';
    const chartHeight = '300px';
    const fullWidthId = '26874172'
    const fullWidthHeight = '300px';
</script>

<!-- MARKUP -->
<header>
    <h1>Public safety Vancouver’s main concern</h1>
    <p class="subhead">Vancouver residents are concerned about public safety and half aren’t convinced the current mayor should get another chance, according to a recent Leger poll commissioned by Postmedia.</p>
</header>

<!-- SIDE-BY-SIDE -->
<div class="graphic-container">
    <div>
        <p>In Vancouver, are things going in the right direction or are they on the wrong track?</p>
        <iframe src='https://flo.uri.sh/visualisation/{chartId01}/embed' title='Interactive or visual content' frameborder='0' scrolling='no' style='width:100%;height:{chartHeight};' sandbox='allow-same-origin allow-forms allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox allow-top-navigation-by-user-activation'></iframe>
    </div>
    <div>
        <p>Does Ken Sim deserve another term or would it be better if someone else won?</p>
        <iframe src='https://flo.uri.sh/visualisation/{chartId02}/embed' title='Interactive or visual content' frameborder='0' scrolling='no' style='width:100%;height:{chartHeight};' sandbox='allow-same-origin allow-forms allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox allow-top-navigation-by-user-activation'></iframe>
    </div>
</div>

<!-- FULL WIDTH -->
<div class="graphic-container full-width">
    <p>Five most important issues facing Vancouver, according to the Leger poll:</p>
    <iframe src='https://flo.uri.sh/visualisation/{fullWidthId}/embed' title='Interactive or visual content' frameborder='0' scrolling='no' style='width:100%;height:{fullWidthHeight};' sandbox='allow-same-origin allow-forms allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox allow-top-navigation-by-user-activation'></iframe>
</div>

<p class="source">Based on a survey of 353 Vancouver residents conducted Dec. 6-10, 2025, using Leger's online panel. Results were weighted by age and gender. The survey format does not allow for a margin of error to be calculated.</p>


<footer>
    <p class="source">Source: Leger</p>
    <!-- flourish logo -->
    <div style='width:100%!;margin-top:4px!important;text-align:right!important;'><a class='flourish-credit' href='https://public.flourish.studio/visualisation/3706064/?utm_source=embed&utm_campaign=visualisation/3706064' target='_top' style='text-decoration:none!important'><img alt='Made with Flourish' src='https://public.flourish.studio/resources/made_with_flourish.svg' style='width:105px!important;height:16px!important;border:none!important;margin:0!important;'> </a></div>
</footer>

<!-- CSS -->
<style>
    .graphic-container > div {
        flex: 1 1 0px;
        margin: 0 5px; 
    }
</style>