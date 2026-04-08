# certification-1
--
-- PostgreSQL database dump
--

-- Dumped from database version 12.22 (Ubuntu 12.22-0ubuntu0.20.04.4)
-- Dumped by pg_dump version 12.22 (Ubuntu 12.22-0ubuntu0.20.04.4)

SET statement_timeout = 0;
SET lock_timeout = 0;
SET idle_in_transaction_session_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;
SET xmloption = content;
SET client_min_messages = warning;
SET row_security = off;

DROP DATABASE universe;
--
-- Name: universe; Type: DATABASE; Schema: -; Owner: freecodecamp
--

CREATE DATABASE universe WITH TEMPLATE = template0 ENCODING = 'UTF8' LC_COLLATE = 'C.UTF-8' LC_CTYPE = 'C.UTF-8';


ALTER DATABASE universe OWNER TO freecodecamp;

\connect universe

SET statement_timeout = 0;
SET lock_timeout = 0;
SET idle_in_transaction_session_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;
SET xmloption = content;
SET client_min_messages = warning;
SET row_security = off;

SET default_tablespace = '';

SET default_table_access_method = heap;

--
-- Name: galaxy; Type: TABLE; Schema: public; Owner: freecodecamp
--

CREATE TABLE public.galaxy (
    galaxy_id integer NOT NULL,
    name character varying(255) NOT NULL,
    description text NOT NULL,
    has_life boolean NOT NULL,
    galaxy_type character varying(100) NOT NULL,
    distance_from_earth numeric(12,2),
    number_of_stars integer DEFAULT 0 NOT NULL
);


ALTER TABLE public.galaxy OWNER TO freecodecamp;

--
-- Name: galaxy_galaxy_id_seq; Type: SEQUENCE; Schema: public; Owner: freecodecamp
--

CREATE SEQUENCE public.galaxy_galaxy_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.galaxy_galaxy_id_seq OWNER TO freecodecamp;

--
-- Name: galaxy_galaxy_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: freecodecamp
--

ALTER SEQUENCE public.galaxy_galaxy_id_seq OWNED BY public.galaxy.galaxy_id;


--
-- Name: moon; Type: TABLE; Schema: public; Owner: freecodecamp
--

CREATE TABLE public.moon (
    moon_id integer NOT NULL,
    name character varying(255) NOT NULL,
    planet_id integer NOT NULL,
    has_life boolean NOT NULL,
    mass_kg numeric(24,2) NOT NULL,
    description text
);


ALTER TABLE public.moon OWNER TO freecodecamp;

--
-- Name: moon_moon_id_seq; Type: SEQUENCE; Schema: public; Owner: freecodecamp
--

CREATE SEQUENCE public.moon_moon_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.moon_moon_id_seq OWNER TO freecodecamp;

--
-- Name: moon_moon_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: freecodecamp
--

ALTER SEQUENCE public.moon_moon_id_seq OWNED BY public.moon.moon_id;


--
-- Name: nebula; Type: TABLE; Schema: public; Owner: freecodecamp
--

CREATE TABLE public.nebula (
    nebula_id integer NOT NULL,
    name character varying(255) NOT NULL,
    type character varying(100) NOT NULL,
    distance_light_years numeric(12,2) NOT NULL,
    visible boolean NOT NULL,
    description text
);


ALTER TABLE public.nebula OWNER TO freecodecamp;

--
-- Name: nebula_nebula_id_seq; Type: SEQUENCE; Schema: public; Owner: freecodecamp
--

CREATE SEQUENCE public.nebula_nebula_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.nebula_nebula_id_seq OWNER TO freecodecamp;

--
-- Name: nebula_nebula_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: freecodecamp
--

ALTER SEQUENCE public.nebula_nebula_id_seq OWNED BY public.nebula.nebula_id;


--
-- Name: planet; Type: TABLE; Schema: public; Owner: freecodecamp
--

CREATE TABLE public.planet (
    planet_id integer NOT NULL,
    name character varying(255) NOT NULL,
    star_id integer NOT NULL,
    is_spherical boolean NOT NULL,
    planet_type character varying(100) NOT NULL,
    diameter_km numeric(12,2) NOT NULL,
    orbital_period_days integer DEFAULT 0 NOT NULL
);


ALTER TABLE public.planet OWNER TO freecodecamp;

--
-- Name: planet_planet_id_seq; Type: SEQUENCE; Schema: public; Owner: freecodecamp
--

CREATE SEQUENCE public.planet_planet_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.planet_planet_id_seq OWNER TO freecodecamp;

--
-- Name: planet_planet_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: freecodecamp
--

ALTER SEQUENCE public.planet_planet_id_seq OWNED BY public.planet.planet_id;


--
-- Name: star; Type: TABLE; Schema: public; Owner: freecodecamp
--

CREATE TABLE public.star (
    star_id integer NOT NULL,
    name character varying(255) NOT NULL,
    galaxy_id integer NOT NULL,
    is_supernova boolean NOT NULL,
    age_in_millions_of_years integer NOT NULL,
    spectral_type character varying(50)
);


ALTER TABLE public.star OWNER TO freecodecamp;

--
-- Name: star_star_id_seq; Type: SEQUENCE; Schema: public; Owner: freecodecamp
--

CREATE SEQUENCE public.star_star_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.star_star_id_seq OWNER TO freecodecamp;

--
-- Name: star_star_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: freecodecamp
--

ALTER SEQUENCE public.star_star_id_seq OWNED BY public.star.star_id;


--
-- Name: galaxy galaxy_id; Type: DEFAULT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.galaxy ALTER COLUMN galaxy_id SET DEFAULT nextval('public.galaxy_galaxy_id_seq'::regclass);


--
-- Name: moon moon_id; Type: DEFAULT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.moon ALTER COLUMN moon_id SET DEFAULT nextval('public.moon_moon_id_seq'::regclass);


--
-- Name: nebula nebula_id; Type: DEFAULT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.nebula ALTER COLUMN nebula_id SET DEFAULT nextval('public.nebula_nebula_id_seq'::regclass);


--
-- Name: planet planet_id; Type: DEFAULT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.planet ALTER COLUMN planet_id SET DEFAULT nextval('public.planet_planet_id_seq'::regclass);


--
-- Name: star star_id; Type: DEFAULT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.star ALTER COLUMN star_id SET DEFAULT nextval('public.star_star_id_seq'::regclass);


--
-- Data for Name: galaxy; Type: TABLE DATA; Schema: public; Owner: freecodecamp
--

INSERT INTO public.galaxy VALUES (1, 'Milky Way', 'Home galaxy', true, 'Spiral', 0.00, 1000000000);
INSERT INTO public.galaxy VALUES (2, 'Andromeda', 'Nearest large spiral', false, 'Spiral', 2537000.00, 2000000000);
INSERT INTO public.galaxy VALUES (3, 'Triangulum', 'A smaller spiral galaxy', false, 'Spiral', 3000000.00, 500000000);
INSERT INTO public.galaxy VALUES (4, 'Whirlpool', 'Also called M51', false, 'Spiral', 23000000.00, 800000000);
INSERT INTO public.galaxy VALUES (5, 'Sombrero', 'Dusty, bright center', false, 'Lenticular', 29000000.00, 600000000);
INSERT INTO public.galaxy VALUES (6, 'Pinwheel', 'Large spiral galaxy', false, 'Spiral', 21000000.00, 900000000);


--
-- Data for Name: moon; Type: TABLE DATA; Schema: public; Owner: freecodecamp
--

INSERT INTO public.moon VALUES (1, 'Moon', 1, false, 734760000000000000.00, 'Earth''s moon');
INSERT INTO public.moon VALUES (2, 'Phobos', 2, false, 1071000000000000.00, 'Mars inner moon');
INSERT INTO public.moon VALUES (3, 'Deimos', 2, false, 238000000000000.00, 'Mars outer moon');
INSERT INTO public.moon VALUES (4, 'Europa', 3, false, 480000000000000000.00, 'Icy moon of Jupiter');
INSERT INTO public.moon VALUES (5, 'Ganymede', 3, false, 1480000000000000000.00, 'Largest moon in Solar System');
INSERT INTO public.moon VALUES (6, 'Callisto', 3, false, 1076000000000000000.00, 'Outer Galilean moon');
INSERT INTO public.moon VALUES (7, 'Titan', 6, false, 1345000000000000000.00, 'Moon of Whirlpool Prime');
INSERT INTO public.moon VALUES (8, 'Rhea', 6, false, 230000000000000000.00, 'Rocky icy world');
INSERT INTO public.moon VALUES (9, 'Enceladus', 6, false, 108000000000000000.00, 'Geologically active moon');
INSERT INTO public.moon VALUES (10, 'Io', 3, false, 893000000000000000.00, 'Volcanically active moon');
INSERT INTO public.moon VALUES (11, 'Triton', 3, false, 214000000000000000.00, 'Captured moon');
INSERT INTO public.moon VALUES (12, 'Luna II', 7, false, 18000000000000000.00, 'Moon of Solari Minor');
INSERT INTO public.moon VALUES (13, 'Sirius Satellite', 8, false, 63000000000000000.00, 'Moon around Sirius IV');
INSERT INTO public.moon VALUES (14, 'Proxima Alpha', 9, false, 78000000000000000.00, 'Companion to Proxima b');
INSERT INTO public.moon VALUES (15, 'Beta Ring', 10, false, 350000000000000000.00, 'Gas giant moon');
INSERT INTO public.moon VALUES (16, 'Gamma Rock', 11, false, 19000000000000000.00, 'Terrestrial moon');
INSERT INTO public.moon VALUES (17, 'Delta Dust', 12, false, 8800000000000000.00, 'Small dwarf planet moon');
INSERT INTO public.moon VALUES (18, 'Epsilon', 11, false, 22000000000000000.00, 'Second moon of Triangulum-2c');
INSERT INTO public.moon VALUES (19, 'Zeta', 12, false, 16000000000000000.00, 'Second moon of Whirlpool Omega');
INSERT INTO public.moon VALUES (20, 'Omicron', 10, false, 430000000000000000.00, 'Large moon of Andromeda Beta');


--
-- Data for Name: nebula; Type: TABLE DATA; Schema: public; Owner: freecodecamp
--

INSERT INTO public.nebula VALUES (1, 'Orion Nebula', 'Emission', 1344.00, true, 'A bright emission nebula');
INSERT INTO public.nebula VALUES (2, 'Crab Nebula', 'Supernova Remnant', 6500.00, true, 'Remnant of a supernova');
INSERT INTO public.nebula VALUES (3, 'Ring Nebula', 'Planetary', 2300.00, true, 'Famous planetary nebula');
INSERT INTO public.nebula VALUES (4, 'Eagle Nebula', 'Emission', 7000.00, true, 'Pillars of creation');
INSERT INTO public.nebula VALUES (5, 'Helix Nebula', 'Planetary', 650.00, true, 'Eye of God');


--
-- Data for Name: planet; Type: TABLE DATA; Schema: public; Owner: freecodecamp
--

INSERT INTO public.planet VALUES (1, 'Earth', 1, true, 'Terrestrial', 12742.00, 365);
INSERT INTO public.planet VALUES (2, 'Mars', 1, true, 'Terrestrial', 6779.00, 687);
INSERT INTO public.planet VALUES (3, 'Jupiter', 1, true, 'Gas Giant', 139820.00, 4333);
INSERT INTO public.planet VALUES (4, 'Kepler-186f', 4, true, 'Exoplanet', 12500.00, 130);
INSERT INTO public.planet VALUES (5, 'Triangulum-1b', 5, true, 'Ice Giant', 49000.00, 480);
INSERT INTO public.planet VALUES (6, 'Whirlpool Prime', 6, true, 'Super Earth', 15000.00, 980);
INSERT INTO public.planet VALUES (7, 'Solari Minor', 1, true, 'Dwarf Planet', 2300.00, 90560);
INSERT INTO public.planet VALUES (8, 'Sirius IV', 3, true, 'Rocky', 9800.00, 183);
INSERT INTO public.planet VALUES (9, 'Proxima b', 2, true, 'Terrestrial', 11400.00, 11);
INSERT INTO public.planet VALUES (10, 'Andromeda Beta', 4, true, 'Gas Giant', 120000.00, 4500);
INSERT INTO public.planet VALUES (11, 'Triangulum-2c', 5, true, 'Terrestrial', 10100.00, 370);
INSERT INTO public.planet VALUES (12, 'Whirlpool Omega', 6, true, 'Dwarf Planet', 3900.00, 760);


--
-- Data for Name: star; Type: TABLE DATA; Schema: public; Owner: freecodecamp
--

INSERT INTO public.star VALUES (1, 'Sol', 1, false, 4600, 'G2V');
INSERT INTO public.star VALUES (2, 'Proxima Centauri', 1, false, 4500, 'M5.5V');
INSERT INTO public.star VALUES (3, 'Sirius', 1, false, 242, 'A1V');
INSERT INTO public.star VALUES (4, 'Andromeda Prime', 2, false, 5000, 'F7V');
INSERT INTO public.star VALUES (5, 'Triangulum Star A', 3, false, 4000, 'K3V');
INSERT INTO public.star VALUES (6, 'Whirlpool Beacon', 4, false, 6000, 'F5V');


--
-- Name: galaxy_galaxy_id_seq; Type: SEQUENCE SET; Schema: public; Owner: freecodecamp
--

SELECT pg_catalog.setval('public.galaxy_galaxy_id_seq', 6, true);


--
-- Name: moon_moon_id_seq; Type: SEQUENCE SET; Schema: public; Owner: freecodecamp
--

SELECT pg_catalog.setval('public.moon_moon_id_seq', 20, true);


--
-- Name: nebula_nebula_id_seq; Type: SEQUENCE SET; Schema: public; Owner: freecodecamp
--

SELECT pg_catalog.setval('public.nebula_nebula_id_seq', 5, true);


--
-- Name: planet_planet_id_seq; Type: SEQUENCE SET; Schema: public; Owner: freecodecamp
--

SELECT pg_catalog.setval('public.planet_planet_id_seq', 12, true);


--
-- Name: star_star_id_seq; Type: SEQUENCE SET; Schema: public; Owner: freecodecamp
--

SELECT pg_catalog.setval('public.star_star_id_seq', 6, true);


--
-- Name: galaxy galaxy_name_key; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.galaxy
    ADD CONSTRAINT galaxy_name_key UNIQUE (name);


--
-- Name: galaxy galaxy_pkey; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.galaxy
    ADD CONSTRAINT galaxy_pkey PRIMARY KEY (galaxy_id);


--
-- Name: moon moon_name_key; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.moon
    ADD CONSTRAINT moon_name_key UNIQUE (name);


--
-- Name: moon moon_pkey; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.moon
    ADD CONSTRAINT moon_pkey PRIMARY KEY (moon_id);


--
-- Name: nebula nebula_name_key; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.nebula
    ADD CONSTRAINT nebula_name_key UNIQUE (name);


--
-- Name: nebula nebula_pkey; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.nebula
    ADD CONSTRAINT nebula_pkey PRIMARY KEY (nebula_id);


--
-- Name: planet planet_name_key; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.planet
    ADD CONSTRAINT planet_name_key UNIQUE (name);


--
-- Name: planet planet_pkey; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.planet
    ADD CONSTRAINT planet_pkey PRIMARY KEY (planet_id);


--
-- Name: star star_name_key; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.star
    ADD CONSTRAINT star_name_key UNIQUE (name);


--
-- Name: star star_pkey; Type: CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.star
    ADD CONSTRAINT star_pkey PRIMARY KEY (star_id);


--
-- Name: moon moon_planet_id_fkey; Type: FK CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.moon
    ADD CONSTRAINT moon_planet_id_fkey FOREIGN KEY (planet_id) REFERENCES public.planet(planet_id);


--
-- Name: planet planet_star_id_fkey; Type: FK CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.planet
    ADD CONSTRAINT planet_star_id_fkey FOREIGN KEY (star_id) REFERENCES public.star(star_id);


--
-- Name: star star_galaxy_id_fkey; Type: FK CONSTRAINT; Schema: public; Owner: freecodecamp
--

ALTER TABLE ONLY public.star
    ADD CONSTRAINT star_galaxy_id_fkey FOREIGN KEY (galaxy_id) REFERENCES public.galaxy(galaxy_id);


--
-- PostgreSQL database dump complete
--


