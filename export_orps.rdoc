`<?php
ini_set('display_errors',1);
ini_set('display_startup_errors',1);
error_reporting(-1);
include_once("config/config.php");
if(!class_exists('report'))
  include("includes/class.report.php");
include("includes/functions.php");
// include("includes/class.people.php");

$page->set_page_title("EXPort");
// DataTables PHP library
//include( "js/DataTables-1.10.10/Editor-PHP-1.5.4/php/DataTables.php" );
$report = new report();
if($isAdmin) {
?>

<!-- DataTables CSS -->
<link rel="stylesheet" type="text/css" href="js/DataTables-1.10.10/media/css/jquery.dataTables.min.css">
<link rel="stylesheet" type="text/css" href="js/DataTables-1.10.10/media/css/buttons.dataTables.min.css">
<link rel="stylesheet" type="text/css" href="js/DataTables-1.10.10/media/css/select.dataTables.min.css">
<link rel="stylesheet" type="text/css" href="js/Editor-PHP-1.5.5/css/dataTables.editor.css">
<div class="col-md-12">
  <h1>EXPort</h1>
  <div class="well well-lg">
    <table id="exporTable" class="display" cellspacing="0" width="100%">
      <thead>
        <tr>
          <th>ID</th>
          <th>Name of Facility</th>
          <th>Facility Function</th>
          <th>Site</th>
          <th>Facility Manager/Designee</th>
          <th>Originator/Transmitter</th>
          <th>Authorized Classifier</th>
          <th>Report Number</th>
          <th>Notification Date</th>
          <th>Latest Update Date</th>
          <th>Division</th>
          <th>Project</th>
          <th>Secretarial Office</th>
          <th>System/Building/Equipment</th>                
          <th>UCNI</th>
          <th>Plant Area</th>
          <th>Discovery Date/Time</th>
          <th>Categorization Date/Time</th>
          <th>Notification SME</th>
          <th>Subject/Title of Occurrence</th>
          <th>Description of Occurrence</th>
          <th>Subcontractors Involved?</th>
          <th>Subcontractors</th>
          <th>Immediate Actions</th>
          <th>ISM</th>
          <th>Cause Code</th>
          <th>Fact Finding</th>
          <th>EOC Number</th>
          <th>EOC Evaluation</th>
          <th>Lessons Learned</th>
          <th>Similar OR's</th>
        </tr>
      </thead>      
        <tbody>    
          <?php include('db.php');
                
            //Join tables to get names for ID's
          $sqlget = "SELECT OccurrenceReport.OccurrenceReportID, OccurrenceReport.FacilityID, OccurrenceReport.FacilityFunctionID, OccurrenceReport.SiteID, OccurrenceReport.FacilityManagerOrDesigneeSNLID, OccurrenceReport.OriginatorSNLNT, OccurrenceReport.DerivativeClassifierSNLID, OccurrenceReport.ReportNumber, OccurrenceReport.ClassificationDate, OccurrenceReport.ModificationDate, OccurrenceReport.Division, OccurrenceReport.ProjectTitle, OccurrenceReport.SecretarialOfficeID, OccurrenceReport.SystemBuildingEquipment, OccurrenceReport.UCNI, OccurrenceReport.TechAreaID, OccurrenceReport.DiscoveryDateTime, OccurrenceReport.CategorizationDateTime, OccurrenceReport.SubjectTitleOfOccurrence, OccurrenceReport.DescriptionOfOccurrence, OccurrenceReport.AreSubcontractorsInvolved, OccurrenceReport.Subcontractors, OccurrenceReport.ImmediateActions, OccurrenceReport.ISMDiscussion, OccurrenceReport.CauseCodeDescription, OccurrenceReport.CritiqueFactFindingPerformed, OccurrenceReport.EOCNumber, OccurrenceReport.EOCEvaluation, OccurrenceReport.LessonsLearnedActivities, OccurrenceReport.SimilarOccurrenceReportNumbers, Facility.FacilityName, FacilityFunction.Description AS facilityDescription, SecretarialOffice.Description AS soDescription, TechArea.TechArea
          FROM OccurrenceReport
          LEFT JOIN Facility ON 
          OccurrenceReport.FacilityID = Facility.FacilityID
          LEFT JOIN FacilityFunction ON
          OccurrenceReport.FacilityFunctionID = FacilityFunction.FacilityFunctionID
          LEFT JOIN SecretarialOffice ON
          OccurrenceReport.SecretarialOfficeID = SecretarialOffice.SecretarialOfficeID
          LEFT JOIN TechArea ON
          OccurrenceReport.TechAreaID = TechArea.TechAreaID
          ORDER BY OccurrenceReport.OccurrenceReportID DESC"; 
          
          $sqldata = mysqli_query($mysqli, $sqlget);
          
  
          while($row = mysqli_fetch_array($sqldata, MYSQLI_ASSOC)) { 
            echo "<tr><td>"; 
            echo $row['OccurrenceReportID'];
            echo "</td><td>";
            echo $row['FacilityName']; 
            echo "</td><td>";  
            echo $row['facilityDescription']; 
            echo "</td><td>"; 
              if(empty($row['SiteID'])) {

                echo "SNL";

              } else {

                echo $SiteID = $row['SiteID'];

              }
            echo "</td><td>";
              if(empty($row['FacilityManagerOrDesigneeSNLID'])) {

                echo $row['FacilityManagerOrDesigneeSNLID'];  

              } else {                   

                echo $FacilityManagerOrDesigneeSNLID = People::get_user_first_last($row['FacilityManagerOrDesigneeSNLID']); 
              }
            echo "</td><td>";
              if(empty($row['OriginatorSNLNT'])) {

                echo $row['OriginatorSNLNT'];

              } else {

                echo $OriginatorSNLNT = People::get_user_first_last($row['OriginatorSNLNT']);

              }
            echo "</td><td>";
              if(empty($row['DerivativeClassifierSNLID'])) {

                echo $row['DerivativeClassifierSNLID'];

              } else {

                echo $DerivativeClassifierSNLID = People::get_user_first_last($row['DerivativeClassifierSNLID']);

              }
            echo "</td><td>"; 
            echo $row['ReportNumber']; 
            echo "</td><td>";
              if($row['ClassificationDate']) {
              
                    $dateFromInput = $row['ClassificationDate'];
                    $createDate = date_create($dateFromInput);
                    $newDate = date_format($createDate, "m-d-Y");
              
                echo $newDate;

              } 
            echo "</td><td>"; 
            // echo $row['ModificationDate']; 
              if($row['ModificationDate']) {
              
                    $dateFromModInput = $row['ModificationDate'];
                    $createModDate = date_create($dateFromModInput);
                    $newModDate = date_format($createModDate, "m-d-Y");
              
                  echo $newModDate;

              } 
            echo "</td><td>"; 
            echo $row['Division']; 
            echo "</td><td>"; 
            echo $row['ProjectTitle']; 
            echo "</td><td>"; 
            echo $row['soDescription']; 
            echo "</td><td>"; 
            echo $row['SystemBuildingEquipment']; 
            echo "</td><td>"; 
            echo $row['UCNI']; 
            echo "</td><td>"; 
            echo $row['TechArea']; 
            echo "</td><td>"; 
            // echo $row['DiscoveryDateTime'];
             if($row['DiscoveryDateTime']) {
              
                    $dateFromDisInput = $row['DiscoveryDateTime'];
                    $createDisDate = date_create($dateFromDisInput);
                    $newDisDate = date_format($createDisDate, "m-d-Y");
              
                  echo $newDisDate;

              }  
            echo "</td><td>"; 
            // echo $row['CategorizationDateTime'];
             if($row['CategorizationDateTime']) {
              
                    $dateFromCatInput = $row['CategorizationDateTime'];
                    $createCatDate = date_create($dateFromCatInput);
                    $newCatDate = date_format($createCatDate, "m-d-Y");
              
                  echo $newCatDate;

              }  
            echo "</td><td>"; 
            // echo $row['NotificationSMEID']; 
            echo "</td><td>";  
            echo $row['SubjectTitleOfOccurrence'];  
            echo "</td><td>"; 
            echo $row['DescriptionOfOccurrence']; 
            echo "</td><td>"; 
            echo $row['AreSubcontractorsInvolved']; 
            echo "</td><td>"; 
            echo $row['Subcontractors']; 
            echo "</td><td>"; 
            echo $row['ImmediateActions']; 
            echo "</td><td>"; 
            echo $row['ISMDiscussion']; 
            echo "</td><td>"; 
            echo $row['CauseCodeDescription']; 
            echo "</td><td>"; 
            echo $row['CritiqueFactFindingPerformed'];  
            echo "</td><td>"; 
            echo $row['EOCNumber']; 
            echo "</td><td>"; 
            echo $row['EOCEvaluation']; 
            echo "</td><td>"; 
            echo $row['LessonsLearnedActivities'];  
            echo "</td><td>"; 
            echo $row['SimilarOccurrenceReportNumbers']; 
            echo "</td></tr>";
          }
          ?>
        </tbody>            
    </table>
  </div>
</div>
<style>
th {
  font-size: 8pt;
  background-color: #d1f3ff !important;
}

tr{
  font-size: 10pt;
}
</style>

<script type="text/javascript" src="js/reportTable.js"></script>
<script type="text/javascript" src="js/DataTables-1.10.10/datatables.min.js"></script>
<script type="text/javascript" charset="utf8" src="js/jquery-1.12.0.min.js"></script>
<script type="text/javascript" src="js/DataTables-1.10.10/jquery.dataTables.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/dataTables.buttons.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/jszip.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/pdfmake.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/buttons.print.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/vfs_fonts.js"></script>
<script type="text/javascript" charset="utf8" src="js/DataTables-1.10.10/extensions/Buttons 1.1.1/buttons.html5.min.js"></script>
<script type="text/javascript" language="javascript" src="js/DataTables-1.10.10/extensions/Select 1.1.0/dataTables.select.min.js"></script>
<script type="text/javascript" language="javascript" src="js/Editor-PHP-1.5.5/js/dataTables.editor.min.js"></script>

<script type="text/javascript" class="init">
  
  $(function () {
    $('#exporTable').DataTable({
       "order": [[ 19, "asc" ]],
   dom: 'Bfrtip',
   buttons: [
          'copy', 'csv', 'excel', 'print'
      ],
      "paging": true,
      "lengthChange": true,
      "searching": true,
      "ordering": true,
      "info": true,
      "autoWidth": true,
      "scrollX": true,
    });
  });

</script> 


<?php
  //end of Admin check
}else {
    echo "<label class=\"col-md-4 control-label\">You must be an admin</label>";
}
?>

`