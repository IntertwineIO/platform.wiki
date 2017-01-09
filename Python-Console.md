# Setup
From the python console (python or ipython):

    from alchy import Manager
    from alchy.model import extend_declarative_base

    from config import DevConfig
    from data.data_process import decode
    from intertwine import IntertwineModel
    from intertwine.trackable import Trackable

    db = Manager(Model=IntertwineModel, config=DevConfig)
    db.create_all()
    session = db.session
    extend_declarative_base(IntertwineModel, session=session)
    Trackable.register_existing(session)  # This loads the whole db and can take 30s or longer
    Trackable.clear_updates()

# Obtaining Instances

There are several ways to obtain instances. All require the model class. For example:
    from intertwine.problems.models import Problem

1. Typical SQLAlchemy approach to obtain instance from database:

        session.query(Problem).filter_by(human_id='homelessness').first()

1. Typical Alchy (or Flask-SQLAlchemy) approach to obtain instance from database:

        Problem.query.filter_by(human_id='homelessness').first()

1. Intertwine's Trackable metaclass approach - for any instances previously loaded from database, e.g. via Trackable.register_existing(session):

        Problem['homelessness']

All models are given a default repr() method by Trackable based on approach #3 such that an instance's repr resolves to the instance when evaluated:

    from intertwine.communities.models import Community
    from intertwine.geos.models import Geo
    from intertwine.problems.models import Problem

    p1 = Problem['homelessness']
    austin = Geo['us/tx/austin']
    co1 = Community[(p1, None, austin)]
