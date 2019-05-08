    <route autoStartup="false">
      <from uri="direct:startDeleteMARC"/>
      <to uri="sql:SELECT m.local_identifier, set_spec FROM metadata_record m, record_set_map r WHERE m.status != 'deleted' AND m.local_identifier = r.local_identifier AND set_spec != 'ycba:incomplete' ORDER BY local_identifier?outputType=StreamList&amp;dataSource=#coboatDS" />
      <split streaming="true">
        <simple>${body}</simple>
        <setHeader headerName="ycba-obj-id">
          <simple>${body['local_identifier']}</simple>
        </setHeader>
        <bean ref="utility" method="aggLido(${header.ycba-obj-id})"/>
      </split>
      <bean ref="utility" method="deleteTask()" />
    </route>

<route autoStartup="true">
      <from uri="quartz2://lidoTimer/startLido?cron=0+30+22+?+*+SAT" />
<route autoStartup="true">
     <from uri="quartz2://lidoTimer/startMarcHarvest?cron=0+0+22+?+*+SAT" />     
<route autoStartup="true">
      <from uri="file://{{harvested.marc}}?recursive=true&amp;noop=true&amp;scheduler=quartz2&amp;scheduler.cron=0+30+22+?+*+SAT" /