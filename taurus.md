[[Back|Code]]

Help on package taurus:

NAME
    taurus - # -*- coding: utf-8 -*-

PACKAGE CONTENTS
    analysis
    importer
    intervening_opportunity
    mst
    network_generators
    path
    route
    sqlite_database
    taurus_leaf
    utils

CLASSES
    taurus.analysis.Analysis(taurus.sqlite_database.SQLiteDatabase)
        Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
    taurus.intervening_opportunity.InterveningOpportunity(taurus.sqlite_database.SQLiteDatabase)
        Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
    taurus.mst.MST(taurus.sqlite_database.SQLiteDatabase)
        Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
    taurus.network_generators.NetworkGenerator(taurus.importer.Importer)
        Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
    taurus.route.Route(taurus.sqlite_database.SQLiteDatabase)
        Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
    
    class Taurus(taurus.route.Route, taurus.intervening_opportunity.InterveningOpportunity, taurus.mst.MST, taurus.network_generators.NetworkGenerator, taurus.analysis.Analysis)
     |  Method resolution order:
     |      Taurus
     |      taurus.route.Route
     |      taurus.intervening_opportunity.InterveningOpportunity
     |      taurus.mst.MST
     |      taurus.network_generators.NetworkGenerator
     |      taurus.importer.Importer
     |      taurus.analysis.Analysis
     |      taurus.sqlite_database.SQLiteDatabase
     |      taurus.taurus_leaf.TaurusLeaf
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, **kwargs)
     |      uploading keyword arguments, if the value is missing field is filled with default value
     |      :param kwargs:
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.route.Route:
     |  
     |  distance(self)
     |      "distance" function creates distances meant as routes between pairs of origin-destination points built from available connections.
     |      Distances are expressed as a set od following data: start_id, end_id, weight, successor id and predecessor id.
     |      Successor id and predecessor id  data allows to tie together distances which are parts of other distances.
     |      Distance data is written in the script using "import_distances" SQL script
     |      :param self:
     |      :return:
     |  
     |  distance_air_lines(self, distance_type='geom')
     |      :param distance_type: 'geom'  for geometrical distance or 'vincenty' for WGS 84 with distance from vincenty algorithm
     |      :return:
     |  
     |  generate_connections(self)
     |      "generate_connections" function creates connections between pairs of points using network geometry and points data.
     |      Each connection is expressed as a set of data - start id, end id and weight.
     |      To do so "create_connection" and "inset_connection" SQL scripts are used.
     |      Results are written in the 'connection' table
     |      :return:
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.intervening_opportunity.InterveningOpportunity:
     |  
     |  build_uniform_rings(self, no_of_rings)
     |      creating selectivity, a parameter describing probability of object choosing a point as a destination,
     |      taking into consideration other point placed between the object and considered point.
     |      Sum of all destinations from table "model_parameters" is selected, then used to calculate selectivity value,
     |      which is later updated in the "model_parameters" table.
     |      Before being written in the table value of selectivity is multiplied by 1 000 000 to include its fractional part with high accuracy.
     |      When selectivity value is used in calculations it is divided by the same number.
     |      :param no_of_rings:
     |      :return: self
     |  
     |  build_weighted_rings(self, weight)
     |  
     |  convolution_cdf(self, destinations, selectivity, conv_a, conv_b)
     |  
     |  convolution_mix(self, origins, selectivity, conv_a, conv_b, alpha)
     |  
     |  create_escape_fraction_selectivity(self, efs)
     |      creating selectivity, a parameter describing probability of object choosing a point as a destination,
     |      taking into consideration other point placed between the object and considered point.
     |      Sum of all destinations from table "model_parameters" is selected, then used to calculate selectivity value,
     |      which is later updated in the "model_parameters" table.
     |      Before being written in the table value of selectivity is multiplied by 1 000 000 to include its fractional part with high accuracy.
     |      When selectivity value is used in calculations it is divided by the same number.
     |      :param efs:
     |      :return: self
     |  
     |  destination_shift(self)
     |  
     |  general_shift(self)
     |  
     |  import_model_parameters(self)
     |      importing model parameters, if the values are not given default values from function init are used
     |      :return: self
     |  
     |  motion_exchange(self)
     |      calculates numbers of transported "objects". Results ae written in the "motion_exchange" table. which describes accurate quantity of transported "objects"
     |      "motion_exchange_fraction" contains the same data in a different form - quantity of transported objects is expressed as a fraction.
     |      Due to the model nature especially importatnt are fraction of "objects" which found destination in a chosen ring and fraction of "objects" which found destinations in the prior rings.
     |      "motion_exchange" function uses data stored in tables "ring", "ring_total" and "model_parameters".
     |      :return: self
     |  
     |  normalize_motion_exchange(self)
     |      function "normalize_motion_exchange" normalizes motion exchange, setting all the objects left in the network to be the new 100% of netwok population
     |      SQL script "normalization" uses tables "motion_exchange_fraction" and creates helper table "temp_motion_exchange_fraction_total".
     |      Table "motion_exchange" is then updated with normalized values.
     |      :return: self
     |  
     |  ring_total(self)
     |      function "ring_total" creates table "ring_total" containing data on number of destinations located in specified ring and sum of all destiantions from rings prior to this ring
     |      :return: self
     |  
     |  save_intopp_parameters(self, suffix)
     |  
     |  save_model_parameters(self, parameter, saved_name)
     |  
     |  origins_shift(self)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.mst.MST:
     |  
     |  minimum_spanning_tree_from_distance(self)
     |  
     |  minimum_spanning_tree_from_network(self)
     |  
     |  mst(self)
     |  
     |  save_bmst_parameters(self, suffix)
     |  
     |  save_bmst_parameters_to_network(self, suffix='supernode', level='Level')
     |  
     |  save_bmst_parameters_to_od_properties(self, suffix='supernode')
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.network_generators.NetworkGenerator:
     |  
     |  make_hex_pattern_network(self, size, delta=0.0001)
     |      Creates hexagonal pattern network. HEXAGONS binded together by edge (like square pattern but with hexagons)
     |      Creates also corresponding origins - destinations points.
     |      origins - destinations are set in way their total sum is 1 for origins and destinations.
     |      Points for abstract network are generated in WSG84 coordinate system starting at point (0,0).
     |      On this level we use globe WSG84 as a Carthesian coordinates system.
     |      Don't use it for
     |      
     |      :param size: How many lines to create on side. 1 by 1 lines create just a hexagon with point inside.
     |      :param delta: Network relative (to earth WSG84) size.
     |      :return:
     |  
     |  make_hexdiagonal_pattern_network(self, size, delta=0.0001)
     |  
     |  make_hexhorny_pattern_network(self, size, delta=0.0001)
     |  
     |  make_square_pattern_network(self, size, delta=0.0001)
     |      Creates square pattern network.
     |      Coresponding origins - destinations points are also created.
     |      origins - destinations are set in way their total sum is 1 for origins and destinations.
     |      Points for abstract network are generated in WSG84 coordinate system starting at point (0,0).
     |      On this level we use globe WSG84 as a Carthesian coordinates system.
     |      Don't use it for
     |      
     |      :param size: How many lines to create. 1 by 1 lines create just a square.
     |      :param delta: Network relative (to earth WSG84) size.
     |      :return:
     |  
     |  make_trianglehex_pattern_network(self, size, delta=0.0001)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.importer.Importer:
     |  
     |  check_geometry(self)
     |  
     |  fix_geometry(self, range)
     |  
     |  import_network_geojson(self, make_two_side=False)
     |  
     |  import_od_geojson(self)
     |  
     |  point_from_network_od(self)
     |  
     |  point_from_od(self)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.analysis.Analysis:
     |  
     |  solve_for_origins(self)
     |      Let A*S=D where D - destination satisfied vector A - motion exchange matrix and S - origins vector.
     |      This function solves S=A\D.
     |      
     |      Stores output in parameters table.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from taurus.sqlite_database.SQLiteDatabase:
     |  
     |  build_sql(self, script_string, args={})
     |  
     |  commit(self)
     |  
     |  do(self, script_name, args={})
     |      script contains ; is script and executed without output
     |      script without ; is for fetching output
     |      
     |      :param script_name:
     |      :param args:
     |      :return:
     |  
     |  get_sql_form_file(self, script_name)
     |  
     |  one(self, script_name, args={})
     |  
     |  table_exists(self, dataset_name)
     |  
     |  transaction(self, script_name, data)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from taurus.taurus_leaf.TaurusLeaf:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

DATA
    __all__ = ['Taurus']

AUTHOR
    Maciej Kamiński Politechnika Wrocławska

FILE
    /Users/maciek/architektura/taurus/taurus/__init__.py


